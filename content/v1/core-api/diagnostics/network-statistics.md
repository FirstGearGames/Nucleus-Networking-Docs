---
title: "Network statistics"
---

> **Using Unity?** See [Reading network statistics in Unity](../../unity/diagnostics/network-statistics-in-unity.md).

`TransportManager` keeps four read-only `long` counters. The engine never resets them.

| Counter | What it counts |
|---|---|
| `TotalBytesSent` | Packet bytes sent. Every redundant resend counts again. |
| `TotalBytesReceived` | Packet bytes received. Every redundant arrival counts again. |
| `TotalStatePacketPayloadBitsSerialized` | State payload bits sent, excluding headers and padding. Each serialized state payload counts once, however many peers it reached. |
| `TotalStatePacketPayloadBitsReceived` | State payload bits received, excluding headers and padding. Every redundant arrival counts again. |

```csharp
long bytesSent = coreManager.TransportManager.TotalBytesSent;
long bytesReceived = coreManager.TransportManager.TotalBytesReceived;
long stateBitsSent = coreManager.TransportManager.TotalStatePacketPayloadBitsSerialized;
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

## See what sent the bytes, tick by tick

`TransportManager.TrafficStatistics` records what this peer sends and receives on each tick of the last 60 seconds: each component type and how many times it was sent, each of its members, the objects that sent the most, client state, and each message and call type. It is a Pro feature, and it is off until you start recording.

```csharp
using System;
using System.Collections.Generic;
using Nucleus.Managers.Transports;

TrafficStatistics trafficStatistics = coreManager.TransportManager.TrafficStatistics;
trafficStatistics.StartRecording();

// ... let the session run, then hold the history still while you read it ...
trafficStatistics.StopRecording();

List<TrafficTick> trafficTicks = new();
List<TrafficEntry> trafficEntries = new();

trafficStatistics.GetTicks(TrafficDirection.Sent, trafficTicks);

foreach (TrafficTick trafficTick in trafficTicks)
{
    trafficStatistics.TryGetEntries(TrafficDirection.Sent, trafficTick.Tick, trafficEntries);

    foreach (TrafficEntry trafficEntry in trafficEntries)
        Console.WriteLine($"Tick {trafficTick.Tick}: {trafficEntry.Kind} {trafficEntry.Type.Name} {trafficEntry.MemberName} sent {trafficEntry.Count} times, {trafficEntry.Bits / 8} bytes");
}

trafficStatistics.StartRecording();
```

- `GetTicks` lists each tick that had traffic, oldest first. `TotalBytes` is everything the transports moved that tick, and `NamedBits` is the part the entries name. The rest is the engine's own overhead and resends.
- `Kind` says what an entry counts: `Component` is a component type, `MemberFull` and `MemberDelta` are a member sent whole or as an update, `Object` is one object's share of a component type, `ClientState` is what a controlling client sends the server, and `Message` and `Rpc` are messages and remote calls.
- An `Object` entry names its object by `SystemId`. Each tick keeps the 20 objects of each component type that sent the most, and one entry whose `SystemId` is `NetworkSystem.UnsetId` sums the rest.
- A value sent to ten peers counts ten times. Received state is counted on the tick it arrived, though it is applied a tick or two later.
- `StopRecording` stops recording and keeps every tick, so the tick you are reading does not drop off. `StartRecording` resumes recording, and `Clear` forgets every tick.
- Enable it in development builds only, because every send and read is recorded while it is on. Reuse your lists: once the history is full, recording and reading allocate nothing.
- In the Free edition, `StartRecording` does nothing and no tick is reported.

## Compare two runs to measure one feature

To measure one feature, read the counters with it on, then off, and compare. A test can assert on `TotalStatePacketPayloadBitsSerialized` and `TotalStatePacketPayloadBitsReceived` to catch a bandwidth regression.
