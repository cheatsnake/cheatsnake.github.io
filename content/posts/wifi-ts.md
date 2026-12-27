+++
title = "Explaining Wi-Fi in TypeScript"
date = 2026-12-27
[extra]
toc = true
go_to_top = true
+++

This article describes the essentials of the Wi-Fi protocol using TypeScript syntax. The TS type system is quite good for describing domain models and business rules, so why not use it to explain things?

## Basic terms

Let's start with the basic terms of the protocol. The first thing we need is identification — unique designators for participants in the network. For that, there are [MAC addresses](https://en.wikipedia.org/wiki/MAC_address).

```ts
/** MAC address (Media Access Control) — the physical address of a device's
 *  network interface. 6 bytes in the format `AA:BB:CC:DD:EE:FF`. */
type MACAddress = string;
```

Each participant in the network — a phone, a computer, a sensor, a home router — has a MAC address so others can address frames to it. Modern phones and laptops, however, often use a randomized locally administered MAC per network (or even per connection) to avoid being tracked, so a MAC is no longer a reliable permanent identifier of a device.

But for humans, working with these addresses is hard. Especially when you need to connect to a device that acts as the source of a network (a router, or a phone acting as an access point). That is why such devices also have an [SSID](<https://en.wikipedia.org/wiki/Service_set_(802.11_network)#Service_set_identifier>), and the MAC address of such a device is called a BSSID.

```ts
/** SSID (Service Set IDentifier) — the "name" of the network.
 *  Up to 32 bytes. This is what you see in the list of Wi-Fi networks. */
type SSID = string;

/** BSSID (Basic Service Set IDentifier) — the MAC address of an access point.
 *  Effectively the "serial number" of a radio interface on the air. */
type BSSID = MACAddress;
```

Next, we need the physical properties of a wireless network. Since this is a radio link, it operates on certain frequencies and has the following parameters:

```ts
/** Frequency band.
 *  2.4 GHz — long range, but slow and noisy.
 *  5/6 GHz — fast, but with a shorter range. */
type Band = "2.4GHz" | "5GHz" | "6GHz";

/** Channel — a slice of the band.
 *  2.4 GHz has 14 of them (13 in practice); 5 GHz has dozens.
 *  All devices in one network must be on the same channel to "hear" each other. */
type Channel = number;

/** Channel width in megahertz. The wider it is, the higher the speed,
 *  but the more interference for neighbors and the shorter the range. */
type ChannelWidth = 20 | 40 | 80 | 160 | 320;

/** Transmit power of the radio.
 *  Often around 15–20 dBm on 2.4 GHz and 17–30 dBm on 5 GHz. */
type TxPower = number; // dBm — decibel-milliwatts

/** Received Signal Strength Indicator (RSSI). The closer to 0, the stronger
 *  the signal. -30 dBm is excellent; -80 dBm is on the edge of audibility. */
type RSSI = number; // dBm
```

## Frames

Devices in a Wi-Fi network communicate using [frames](https://en.wikipedia.org/wiki/802.11_frame_types).

```ts
/** An 802.11 frame — an "envelope" on the radio air. */
interface Frame {
  readonly frameControl: FrameControl; // system header
  // how many microseconds to "occupy" the air
  readonly duration: number;
  readonly address1: MACAddress; // receiver address
  readonly address2?: MACAddress; // transmitter address
  readonly address3?: MACAddress; // usually the BSSID
  // frame number (protects against duplicates)
  readonly sequenceControl?: number;
  readonly address4?: MACAddress;
  // Quality of Service (QoS) prioritization
  readonly qosControl?: QoSClass;
  // High Throughput (HT) control
  readonly htControl?: Uint8Array;
  readonly body: Uint8Array; // payload (may be encrypted)
  readonly fcs: Uint8Array; // Frame Check Sequence (aka checksum)
}
```

Every frame belongs to one of three types:

```ts
type FrameType = "management" | "control" | "data";
```

Each frame includes a header with system information:

```ts
/** Frame Control — the first 2 bytes of a frame. */
interface FrameControl {
  readonly version: 0; // 802.11 protocol version
  readonly type: FrameType;
  // subtype (numbers below): beacon=8, probe req=4, ack=13...
  readonly subtype: number;
  // heading into the Distribution System (DS)?
  readonly toDS: boolean;
  // did the frame come from the Distribution System?
  readonly fromDS: boolean;
  // is this a retransmission (the first one was lost)?
  readonly retry: boolean;
  readonly protected: boolean; // is the body encrypted?
}
```

A frame can have a priority. For example, a frame carrying voice data takes precedence over a frame carrying regular data (e.g. files).

```ts
/** Quality of Service (QoS) class. */
type QoSClass = "voice" | "video" | "best-effort" | "background";
```

So, by filling in the fields of a frame with appropriate values, you get frames for various purposes.

For example, a [beacon](https://en.wikipedia.org/wiki/Beacon_frame) frame, periodically broadcast by a device acting as an access point, may look like this:

```ts
const Beacon: Frame = {
  frameControl: { type: "management"; subtype: 8 },
  address1: "ff:ff:ff:ff:ff:ff", // broadcast address — for everyone
  address2: "a1:b2:c3:11:22:33", // BSSID
  address3: "a1:b2:c3:11:22:33", // BSSID
  // [Timestamp 8B | Beacon Interval 2B | Capability Info 2B | SSID | ... ]
  body: new Uint8Array(42),
  fcs: 0xffffffff,
};
```

And many other frames for management, control, or plain data transfer:

- ProbeRequest — a management frame sent by a station to discover Wi-Fi networks and APs (SSID, rates, supported standards).
- ProbeResponse — a management frame in which an AP responds to a ProbeRequest with network parameters: SSID, capabilities, supported rates, etc.
- AuthenticationFrame — a management frame for authentication between a station and an AP in 802.11 (Open System, Shared Key, and others).
- AssociationRequest — a management frame in which a station asks an AP to join the Basic Service Set (BSS) after authentication.
- AssociationResponse — a management frame in which an AP answers an AssociationRequest: accept/reject and assignment of an AID.
- DeauthFrame — a management frame for deauthentication, breaking the authentication/link between a station and an AP.
- RTSFrame — a Request to Send control frame for reserving the medium and protecting against collisions/hidden nodes.
- CTSFrame — a Clear to Send control frame, granting permission to transmit after an RTS and confirming the medium reservation.
- DataFrame — a data frame carrying upper-layer payload (IP, ARP, etc.) between Wi-Fi devices.
- ACK (acknowledgement) — a control frame confirming the reception of a unicast frame; sent by the receiver after successful reception.

## Access point (AP)

Typically, the central node of a local network is the Wi-Fi router. It is responsible for managing traffic between devices, forwarding frames to the right recipients. Such a device is called an [access point](https://en.wikipedia.org/wiki/Wireless_access_point). Your phone can also act as one when it shares internet by creating its own software access point (SoftAP), as can, for example, an [ESP32-series](https://en.wikipedia.org/wiki/ESP32) microcontroller.

In a classic home network, the Wi-Fi router is connected to the internet provider by cable, so packets can leave the local network and travel to devices in other networks via your [internet service provider (ISP)](https://en.wikipedia.org/wiki/Internet_service_provider).

```ts
/* ----------------------------------------------------------------------------
 * AP (Access Point) — the "central radio hub" of the network.
 * Commands the air: broadcasts beacons, accepts clients,
 * hands out keys and airtime schedules.
 * -------------------------------------------------------------------------- */

interface AccessPoint {
  readonly ssid: SSID;
  readonly bssid: BSSID;
  readonly channel: Channel;
  readonly band: Band;
  readonly channelWidth: ChannelWidth;
  readonly txPower: TxPower;

  /** Hide/show the SSID (AP hidden mode). */
  setHiddenSSID(on: boolean): void;

  /** Switch the channel — for example, if the current one is occupied by neighbors. */
  switchChannel(channel: Channel, width: ChannelWidth): void;

  /** Accept a Probe Request and decide whether to answer.
   *  A hidden AP ignores wildcard probes (empty SSID) and replies only
   *  to directed probes naming the exact SSID. */
  handleProbeRequest(request: Frame): Frame | null;

  /** The first, formal handshake — Authentication. */
  authenticate(request: Frame): Frame;

  /** Accept a client's Association Request into the network. */
  associate(request: Frame): Frame;

  /** Run the 4-way handshake — key exchange. */
  fourWayHandshake(station: Station): Promise<Frame>;

  /** Kick a client out of the network for a reason. */
  deauthenticate(station: Station, reason: number): Frame;

  /** Send a frame to a specific client (encrypted with the personal
   *  Pairwise Transient Key, PTK). */
  sendData(station: Station, data: Uint8Array, qos?: QoSClass): Frame;

  /** Broadcast to everyone (encrypted with the Group Temporal Key, GTK). */
  broadcast(data: Uint8Array): Frame;

  /** Forward traffic into the Ethernet cable leading to the provider/internet. */
  forwardToDistributionSystem(frame: Frame): void;
  forwardFromDistributionSystem(frame: Frame, to: MACAddress): void;
}
```

Beyond the properties of a specific access point, we can highlight the functions such a device performs.

For example, an access point can hide its name (`setHiddenSSID()`). Note that it keeps broadcasting Beacon frames — the SSID inside them just becomes zero-length, so clients still see the BSS and its BSSID, only not the network name. To interact with a hidden access point, other devices send a **directed Probe Request** naming the exact SSID. The access point, in turn, processes such requests (`handleProbeRequest()`): it ignores wildcard probes (with an empty SSID) and replies with a **Probe Response** only to those naming the right SSID — although some APs answer everything anyway, leaking the name. Keep in mind that "hidden" is not a security feature: the SSID is still visible in the probe and association frames of the clients themselves.

`authenticate()` — the client sends an Authentication frame (Open System, Shared Key, etc.), and the AP answers with an Authentication response.

`associate()` — the client sends a join request (Association Request), negotiating rates, channel width, and standards. The AP registers the client in its table and assigns it an AID (Association ID).

`fourWayHandshake()` — the key [security step](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#Four-way_handshake). First, both sides need a shared secret, the Pairwise Master Key (PMK). In WPA2-PSK (Wi-Fi Protected Access with a pre-shared key) the passphrase is turned into the PMK with a salted hash (the SSID is the salt); in WPA3 the PMK comes from SAE (Simultaneous Authentication of Equals), and in enterprise networks from the login exchange with the authentication server. During the handshake the AP and the client prove they know the PMK with a message integrity check (MIC), without ever transmitting the key itself. Both sides then derive the same personal PTK (for one-on-one communication) from the PMK, both MAC addresses, and random values exchanged during the handshake. The AP generates the group [GTK](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#Group_key_handshake) for broadcasts/multicasts and sends it encrypted in message 3; later updates use a separate group key handshake.

`sendData(...)` and `broadcast(...)` — after a successful handshake, the link opens and regular payload exchange begins.

`forwardToDistributionSystem()` and `forwardFromDistributionSystem()` — act as a proxy, relaying frames further (to the provider) when the intended recipient is not found in the local network. The provider, in turn, may not find the address in its own network either and pass the traffic on to a higher-level provider — this is how traffic leaves the local network and travels across the internet.

## Station (STA)

Any other device in a Wi-Fi network is called a [station](<https://en.wikipedia.org/wiki/Station_(networking)>) (a tablet, a laptop, a sensor).

```ts
interface Station {
  readonly mac: MACAddress;

  /** Listen to the air and collect a list of visible networks.
   *  Two ways to do it: passive (wait for beacons) and active (Probe Requests). */
  scan(): Promise<ScanResult[]>;

  /** Connect to a network: the whole chain
   *  auth → assoc → handshake. */
  connect(ap: ScanResult, credentials: Credentials): Promise<AssociationResult>;

  /** Send a data frame through the AP. */
  sendData(data: Uint8Array, qos?: QoSClass): Frame;

  /** Check whether the link is alive: measure latency and loss. */
  ping(rttSamples: number): LinkStats;

  /** Break the link. */
  disconnect(reason: number): Frame;
}
```

Among the interesting functions is `scan()` — scanning the air for access points. The result of the search looks roughly like this:

```ts
/** Devices found during a scan. */
interface ScanResult {
  readonly ssid: SSID;
  readonly bssid: BSSID;
  readonly channel: Channel;
  readonly band: Band;
  readonly rssi: RSSI; // signal strength
  // Wi-Fi Protected Access (WPA) standard
  readonly security: "open" | "WPA2" | "WPA3";
}
```

When connecting, `connect()` exchanges **Credentials**, which differ depending on the [security standard](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access): a single password shared by all devices (`PSK` in [WPA2](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access#WPA2)), its more modern version resistant to offline dictionary attacks (`SAE` in [WPA3](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access#WPA3)), or an individual username and password for each employee via an authentication server (`enterprise`). The `kind` field works as a discriminant tag, letting the program determine the exact authentication protocol and pick the right scenario for verifying the credentials. In response, the device receives the necessary encryption keys.

```ts
type Credentials =
  // access point password
  | { kind: "psk"; passphrase: string }
  // WPA3 password
  | { kind: "sae"; passphrase: string }
  // corporate login
  | { kind: "enterprise"; username: string; password: string };

/** The outcome of a connection. */
interface AssociationResult {
  readonly aid: number; // "membership number" assigned by the AP
  readonly ptk: PTK; // traffic encryption key
  readonly gtk: GTK; // broadcast/multicast key
}
```

There is also `ping()` for checking the link with the access point (whether it is alive):

```ts
/** Link statistics. */
interface LinkStats {
  readonly rssi: RSSI;
  readonly rttMs: number; // Round-Trip Time — "there and back" time
  readonly lossPercent: number; // share of lost frames
}
```

## Peer-to-peer (P2P) mode (Wi-Fi Direct)

Besides the classic "access point → clients" model, there is a [peer-to-peer](https://en.wikipedia.org/wiki/Wireless_LAN#Peer-to-peer) mode where devices talk to each other directly, without an intermediate access point. This standard is called [Wi-Fi Direct](https://en.wikipedia.org/wiki/Wi-Fi_Direct) and is used, for example, for screen mirroring ([Miracast](https://en.wikipedia.org/wiki/Miracast)), fast file transfer, etc. In this case, one of the devices becomes a "virtual access point" — the **Group Owner** — and such a session is called a **Group**.

```ts
interface P2PDevice extends Station {
  readonly deviceName: string;

  /** Search for other P2P devices. */
  discover(): Promise<P2PDevice[]>;

  /** Create a group and become the "virtual access point" in it (Group Owner). */
  becomeGroupOwner(): AccessPoint; // the device takes on the AP role

  /** Join someone else's group as a client. */
  joinGroup(owner: AccessPoint, credentials: Credentials): Promise<AssociationResult>;
}
```

## Mesh mode

In large spaces, a single access point is often not enough, so a [Mesh network](https://en.wikipedia.org/wiki/Wireless_mesh_network) of several nodes is set up. All nodes broadcast under the same network name (SSID) and password, but behind the scenes they communicate with each other as a single whole. To a phone or laptop, such a group of nodes looks like one ordinary access point.

```ts
interface MeshNode extends AccessPoint {
  /** Inter-node link of the mesh (usually a dedicated radio module). */
  backhaulLink: { to: MeshNode; rttMs: number } | null;

  /** 802.11k: share a neighbor report with the client. */
  sendNeighborReport(station: Station, candidates: MeshNode[]): void;

  /** 802.11v: suggest a target node via BSS Transition Management. */
  suggestTarget(station: Station, target: MeshNode): void;
}
```

In a Mesh system, nodes monitor a client's signal level ([RSSI](https://en.wikipedia.org/wiki/Received_signal_strength_indicator)). When you walk from the living room to the kitchen, the client decides for itself to roam; the nodes only help it. The current node can send an [802.11k](https://en.wikipedia.org/wiki/IEEE_802.11k-2008) neighbor report with candidate APs and an [802.11v](https://en.wikipedia.org/wiki/IEEE_802.11v) BSS Transition Management suggestion of a target. For faster roaming, [802.11r](https://en.wikipedia.org/wiki/IEEE_802.11r-2008) and key-caching schemes let the target node derive a fresh PTK without repeating the full authentication.

The PTK itself is never transferred between APs: it is bound to the specific client–AP pair and to the key exchange that created it, so passing it over the backhaul would violate [802.11i](https://en.wikipedia.org/wiki/IEEE_802.11i-2004). The nodes coordinate the transition, and the target node derives a fresh PTK.

There is a link between Mesh nodes called the [Backhaul](<https://en.wikipedia.org/wiki/Backhaul_(telecommunications)#WiFi_mesh_networks_for_wireless_backhaul>). It can be a wireless channel (with a dedicated radio module, so the main one isn't overloaded) or a wired one ([Ethernet](https://en.wikipedia.org/wiki/Ethernet)).
