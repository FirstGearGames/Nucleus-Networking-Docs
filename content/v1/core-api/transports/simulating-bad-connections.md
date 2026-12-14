---
title: "Simulating latency, jitter and loss"
---

> **Using Unity?** See [Simulating a bad connection in the editor](../../unity/transports/simulating-bad-connections-unity.md).

A loopback connection is instant and lossless. A transport can make it behave like a real connection so you can test bad-link behavior on demand.

## Describe the connection with NetworkConditions

`NetworkConditions` is a struct in `Nucleus.Transports`. Its default simulates nothing.

| Field | Meaning |
|---|---|
| `LatencyMilliseconds` | One-way delay added to every packet sent. |
| `JitterMilliseconds` | Extra delay on top of the latency: each packet gets a fresh random amount below this figure, so packets arrive at different times. |
| `PacketLossChance` | Chance, from 0 to 1, that a packet is dropped. `0.2f` drops one in five. |
| `OutOfOrderChance` | Chance, from 0 to 1, that a packet is held back until after packets sent later. |
| `DuplicateChance` | Chance, from 0 to 1, that a packet is also sent a second time. |
| `BurstLossChance` | Chance, from 0 to 1, that a packet starts a burst of loss. |
| `BurstLossMilliseconds` | How long a burst lasts. Every packet sent during it is dropped. |
| `Seed` | Fixes the random choices, so a test repeats them for the same packets. `0` (default) varies them every run. A networked run can still differ, because how many packets are sent and when depends on timing. To replay a failing run, pick a seed, log it and set it. |

```csharp
using Nucleus.Transports;

NetworkConditions networkConditions = new()
{
    LatencyMilliseconds = 100,
    JitterMilliseconds = 40,
    PacketLossChance = 0.1f,
};
```

## Start from a preset

Four presets describe common connections. Each one returns a fresh value, so you can change a field before using it.

| Preset | Round trip | What it simulates |
|---|---|---|
| `NetworkConditions.LocalNetwork` | 2 ms | A local network. |
| `NetworkConditions.Broadband` | about 60 ms | Home broadband with light jitter and rare loss. |
| `NetworkConditions.Mobile` | about 115 ms | A mobile connection with 1% loss and occasional short bursts of loss. |
| `NetworkConditions.PoorMobile` | 150 ms | A weak mobile connection with heavy jitter and 5% loss. |

```csharp
NetworkConditions networkConditions = NetworkConditions.Mobile;
networkConditions.Seed = 1234;
```

## Apply the conditions

1. Add the transport.
2. Set the conditions. `Synapse` applies them at once, even on a link that is already connected, so you can also turn them on, change them or turn them off mid-session.
3. Connect.

```csharp
// Every transport.
coreManager.TransportManager.SetNetworkConditions(networkConditions);

// Only Synapse transports.
coreManager.TransportManager.SetNetworkConditions<Synapse>(networkConditions);

// Pass null to go back to a clean connection.
coreManager.TransportManager.SetNetworkConditions(null);
```

If no transport of the named type has been added, the call logs a message and does nothing. You can also call `transport.SetNetworkConditions(networkConditions)` and `transport.GetNetworkConditions()` on one transport.

To read the conditions back, ask for one type or for every transport. The list for every transport is pooled, one entry per transport in `TransportManager.Transports` order; return it when done:

```csharp
NetworkConditions? synapseConditions = coreManager.TransportManager.GetNetworkConditions<Synapse>();

List<NetworkConditions?> everyTransportsConditions = coreManager.TransportManager.RentNetworkConditions();
// Read the entries here.
ListPool<NetworkConditions?>.Return(everyTransportsConditions);
```

Conditions belong to a transport. A test running a server `CoreManager` and a client `CoreManager` side by side sets each one separately.

## Know what each transport supports

- A transport that cannot simulate logs a warning when you set conditions, and reads back null. One that can may support only some fields.
- `Synapse` supports everything except `DuplicateChance`, which it ignores. It holds an out-of-order packet back by up to 100 ms. A burst of loss silences everything one socket sends, so on a server it hits every client at once.
- The test harness simulates every field, separately for each connection and direction. See [Writing automated networked tests](../diagnostics/automated-network-tests.md).
- `Synapse` sends its connection setup packets, the handshake and NAT traversal probes, with no simulated delay or loss. A connection always opens, so a successful connect proves nothing about the handshake on that link.

## Loss applies to each direction separately

Each peer drops packets it sends. With `PacketLossChance = 0.2f` on both peers, a round trip survives less than 80% of the time, because either leg can be dropped.

## Check the result

- Confirm the peer ends up holding exactly what the server holds, despite the drops.
- Read what the link actually measured from `Connection`, to confirm the conditions took effect:
  - `RoundTripTimeMilliseconds`: the smoothed round trip time.
  - `RoundTripTimeDeviationMilliseconds`: how far samples typically stray from it, which is the measured jitter.
  - `PacketLossPercentage`: the measured loss.
