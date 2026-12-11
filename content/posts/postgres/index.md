+++
title = "Postgres internals"
date = 2026-12-11
[extra]
toc = true
go_to_top = true
+++

This is a simple high-level overview of Postgres internal mechanisms. They are quite important if you want to understand the nature of most problems that you can face in production environments.

## On-disk storage and pages

Postgres is a database management system (DBMS). A database itself is a file with data organized according to special rules, while the DBMS is the smart system that efficiently operates on the data in those databases.

![Pages](./pages.png)

Postgres creates a separate database file for each table. Inside, such a file consists of fixed-size **8 KB pages**, which are the smallest unit of exchange with the disk. A page itself consists of a set of tuples — specially formatted byte blocks, one per table row.

Pages can be scattered arbitrarily; there is no guaranteed order among them. That is why this file is a heap of pages.

> Over time, as one table grows, such a file can be split into several segment files.

## Buffer cache

![shared_buffers](./shared_buffers.png)

All data read from disk goes into a special buffer in RAM — the **shared_buffers**. So frequently requested data will most likely be read from disk only once, and every subsequent access is faster because it reads straight from RAM.

All modifications to table rows also happen inside this same buffer. When a row is modified it is marked as "dirty" — i.e. not yet saved to disk. After a while a special process flushes it to disk.

## Connections

![connections](./connections.png)

Every new connection to the Postgres server is a **separate process** on that server. This mechanism provides reliable isolation between clients. For example, a crash of one application's connection process does not affect database work in another application at all.

At the same time, this mechanism caps the maximum number of connections to the DB, because a process is far more expensive than a thread. You have to manage the connection pool wisely so as not to overload the server with hundreds of processes that spend most of their time on context switching.

## WAL (write-ahead log)

All operations on table data are performed directly in RAM — in the shared buffers. This creates a risk of data loss, e.g. if the DB process crashes or the power is cut abruptly.

![WAL](./wal.png)

To solve this problem, every data operation is first written to a special **WAL (write-ahead log)** on disk. Such a write is cheap, since data is simply appended sequentially to the end of the log.

If something goes wrong and the process terminates unexpectedly, after a restart the log lets you easily reconstruct the chronology of events and flush all unsaved data to disk. The periodic flush operation is also marked in the log as a checkpoint, which signals that records older than this mark are no longer needed.

As a nice bonus, having such a log enables streaming replication to another server. The other server simply reads new records in the log and applies them to its own disk in batches, thereby maintaining a replicated copy of the data.

> As a rule, a single WAL file grows to 16 MB and then a new one is created. Once all records in a WAL file become unnecessary, that file is deleted from disk.

## MVCC: row versioning

![MVCC](./mvcc.png)

Every operation on a row is stored as a separate, full-fledged instance of that row — a new version. This is much faster and simpler than finding the needed record on disk and modifying or deleting it.

Each operation has its own identifier — a sequence number. That is why two system fields are added to every row version:

- **xmin** — the number of the operation that created this version of the row.
- **xmax** — the number of the operation that created a new version of the row, thereby marking this version as no longer current. In the current row version this value is 0.

Thanks to these fields, for every operation (transaction) the system easily determines who can see which rows and which ones they cannot.

This approach makes it possible to roll back any transaction without having to undo anything — unfinished versions simply remain invisible.

Over time such versions have to be cleaned up so they don't fill up space. For this there is the Vacuum operation, which removes all unnecessary versions that are not visible to anyone.

> That is why a long-hanging transaction blocks the data cleanup process.

## Indexes

![B-tree index](./index.png)

Let's look at the index mechanism separately, using the classic B-tree index as an example. At the storage level, indexes are stored in the same 8 KB pages on disk, with a few peculiarities:

- In a regular table, data is simply appended into free space on a page; in an index page, data is strictly sorted by key value.
- Each index page holds a link to the previous page and to the next one. Thus the data is linked into a sequential chain.
- An entry in such a page stores the value of the indexed column and exact references to rows in the main table.

A B-tree index suits all comparable data (numbers, strings, dates). Uniqueness is not required; identical values are stored next to each other.

Such a tree grows level by level, bottom-up. First there is a single page holding, say, 400 entries. As soon as it overflows, it splits into two new pages, A and B. Above these pages a new root page is created, which routes entries 1–200 to page A and entries 201–400 to page B. This growth process is extremely slow, so the needed element can be found through such an index in 2–4 steps on average.

> Moreover, the upper levels of the index take up very little space, so they will almost always be in the shared buffers in RAM.

## Planner and statistics

How to execute a particular query is decided by the query planner based on statistics collected over the DBMS's recent operation. The presence of background processes for cleaning up data helps efficiently gather information about the data in tables: the most frequent values and their shares, the spread of ranges, the fraction of NULLs, and so on.

Thanks to this, it can very quickly evaluate several execution paths for a query (for each of its parts) and choose the one that is cheapest at the moment.

That is exactly why stale statistics = a bad plan. For example, after importing a large amount of new data. And that is also why an index is not always used even when one exists. It is often cheaper to read all the data sequentially than to jump through the index thousands of times — for instance, when the query covers a large portion of the table.

## Recap

This is a fairly superficial overview, but it gives a coherent picture of how Postgres works. Now at least you will understand exactly where to dig when queries suddenly become slow or the disk starts growing faster.
