---
title: "Network statistics"
---

> **Using Unity?** See [Reading network statistics in Unity](../../unity/diagnostics/network-statistics-in-unity.md).

`TransportManager` keeps four read-only `long` counters. The engine never resets them.

| Counter | What it counts |
|---|---|
| `TotalBytesSent` | Packet bytes sent. Every redundant resend counts again. |
| `TotalBytesReceived` | Packet bytes received. Every redundant arrival counts again. |
| `TotalStatePacketPayloadBitsSent` | State payload bits sent, excluding headers and padding. Each serialized state payload counts once, however many peers it reached. |
| `TotalStatePacketPayloadBitsReceived` | State payload bits received, excluding headers and padding. Every redundant arrival counts again. |

```csharp
long bytesSent = coreManager.TransportManager.TotalBytesSent;
long bytesReceived = coreManager.TransportManager.TotalBytesReceived;
long stateBitsSent = coreManager.TransportManager.TotalStatePacketPayloadBitsSent;
long stateBitsReceived = coreManager.TransportManager.TotalStatePacketPayloadBitsReceived;
```

## The two kinds of counter answer different questions

The byte counters answer "what did the link carry", including headers and every redundant copy. The state bit counters answer "what did replication cost". Sending one state payload to many peers, or resending over an unreliable link, moves the byte counters more than the bit counters. That gap is expected.

## Sample twice to read a rate

The counters are totals for the manager's lifetime. Sample, wait, sample again and subtract:

```csharp
long before = coreManager.TransportManager.TotalBytesSent;
// ... wait one second ...
long after = coreManager.TransportManager.TotalBytesSent;
long bytesPerSecond = after - before;
```

Divide a state bit difference by eight to get bytes.

## See what sent the bytes

`TransportManager.TrafficStatistics` breaks down what this peer sends by each member of each component type, each component's client state, and each message and call type. It is a Pro feature, and it is off until you enable it.

```csharp
using System;
using System.Collections.Generic;
using Nucleus.Managers.Transports;

TrafficStatistics trafficStatistics = coreManager.TransportManager.TrafficStatistics;
trafficStatistics.Enable();

// ... let the session run ...

List<TrafficEntry> trafficEntries = new();
trafficStatistics.GetEntries(trafficEntries);

foreach (TrafficEntry trafficEntry in trafficEntries)
    Console.WriteLine($"{trafficEntry.Kind} {trafficEntry.Type.Name} {trafficEntry.MemberName}: {trafficEntry.BitsSent / 8} bytes in {trafficEntry.SendCount} sends");
```

- `Kind` says what an entry counts: `MemberFull` is a member sent whole, as when an object spawns for a peer, `MemberDelta` is a member sent as an update, `ClientState` is what a controlling client sends the server, and `Message` and `Rpc` are messages and remote calls.
- A value sent to ten peers counts ten times, in both `BitsSent` and `SendCount`.
- The entries add up to less than `TotalBytesSent`, because the engine's own overhead and redundant resends belong to no entry.
- `Clear` sets every count back to zero, and `Disable` stops counting and keeps the counts.
- Enable it in development builds only, because every send is counted while it is on. Reuse one list for `GetEntries`: once each kind of traffic has been sent once, counting and reading allocate nothing.
- In the Free edition, `Enable` does nothing and `GetEntries` returns no entries.

## Compare two runs to measure one feature

The counters and the breakdown cover the whole manager, not one object. To measure one feature, read them with it on, then off, and compare. A test can assert on `TotalStatePacketPayloadBitsSent` and `TotalStatePacketPayloadBitsReceived` to catch a bandwidth regression.
