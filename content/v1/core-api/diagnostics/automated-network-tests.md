---
title: "Writing automated networked tests"
---

Nucleus ships a test harness that runs a server and its clients inside one process, on simulated time. A networked scenario becomes an ordinary unit test: it runs in milliseconds, it never waits on the real clock, and the same seed repeats the same run exactly.

The harness is in every edition, in the `Nucleus.Testing` assembly. Only your tests reference it, so none of it reaches a game build.

## Add the harness to your test project

- **In a .NET test project**, reference `Nucleus.Testing.dll` next to `Nucleus.dll`. It works with xUnit, NUnit or MSTest.
- **In Unity**, `Nucleus.Testing.dll` sits beside `Nucleus.dll` in `Assets/Nucleus` and is limited to the editor. Open your test assembly definition, turn on **Override References**, and add `Nucleus.Testing.dll` to its **Assembly References**. For play-mode tests, also add `Nucleus.Testing.Unity` to its **Assembly Definition References**.

Then add `using Nucleus.Testing;` to your test file.

## Your first test builds a network, connects a client and checks a value

```csharp
[Test]
public async Task ScoreReachesTheClient()
{
    BridgeNetwork network = new(seed: 1234);
    CoreManager server = await network.StartServerAsync(RegisterGameTypes);
    CoreManager client = await network.AddClientAsync(RegisterGameTypes);

    // Wait, in simulated time, until the client has joined.
    network.RunUntil(() => client.TransportManager.IsClientStarted);

    // Spawn and change something on the server here, then wait for every client to agree on it.
    network.RunUntil(() => network.HaveConverged(scoreboardId, ReadScore));

    await network.ShutdownAsync();
}
```

`RegisterGameTypes` stands for whatever your game does to each `CoreManager` before it connects, such as registering types and setting options. A peer the network builds is a plain `CoreManager` with no Unity scene. To test your prefabs, MonoBehaviours and physics, hand it your scene's `CoreManager`, as [Testing a Unity scene](#testing-a-unity-scene) shows.

## Time moves only when your test moves it

- `AdvanceTicks(count)` runs that many server ticks.
- `AdvanceMilliseconds(milliseconds)` runs any length of time, so a delay can end partway through a tick.
- `RunUntil(condition, timeoutMilliseconds)` runs until the condition holds. If it never does, it throws `BridgeTimeoutException` once the timeout has passed in simulated time. A 30-second timeout takes no real time.

Each frame runs the server first and then the clients in the order they joined. Turn on `ClientShuffleEnabled` to run the clients in a different order each frame, which catches code that assumes one client always goes first.

## You can put any network between the server and a client

`SetConditions` sets one direction of one client's connection. `NetworkRole.Server` is the direction from the server to the client, and `NetworkRole.Client` is the way back.

```csharp
network.SetConditions(client, NetworkRole.Server, NetworkConditions.Mobile);
network.SetConditions(client, NetworkRole.Client, new NetworkConditions { LatencyMilliseconds = 80, PacketLossChance = 0.05f });
```

- Four presets describe common connections: `NetworkConditions.LocalNetwork`, `Broadband`, `Mobile` and `PoorMobile`. The same presets work on the Synapse transport in a real game.
- Every field of `NetworkConditions` is simulated, including jitter, reordering, duplicates and bursts of loss.
- `DropNextPackets(client, sender, count)` loses exactly the next packets sent that way.
- `StartOutage(client, milliseconds)` silences the connection in both directions. An outage at least as long as the connected timeout disconnects the client, as a real one would.
- Reliable messages are never lost. One that a real network would lose arrives late instead, and the reliable messages after it wait for it.

## Clients can join, leave and take over as host

- `StartHostAsync` starts a host instead of a dedicated server.
- `RemoveClientAsync(client)` disconnects a client, and `AddClientAsync(client)` brings it back.
- `MigrateHostAsync(client)` hands the session to a client, which becomes the host while everyone else reconnects to it.
- A kick reaches the client exactly as it would over a real connection.

## The harness tells you what was sent

- `GetTraffic(client, sender)` counts the packets and bytes sent and delivered, and the packets dropped, delayed and duplicated.
- Set `PacketLogEnabled` to keep a `PacketLog` of every packet: when it was sent and delivered, its tick, its size and what happened to it. It is off by default.
- `HaveConverged(systemId, readValue, comparer)` checks that the server and every client hold an object and read the same value from it. Pass a comparer with a tolerance for floating-point values.

## A seed makes every run repeatable

Every random choice the harness makes comes from the seed you pass to `BridgeNetwork`. When a test fails, the timeout message prints the seed; build the network with that seed to repeat the failure exactly.

`BridgeNetwork.CheckDeterminismAsync(body, seed)` runs a test body twice and fails if anything sent differs between the two runs. It catches game code that reads the real clock or uses unseeded random numbers. To keep your tests repeatable:

- Read time from `CoreManager.NetworkClock`, never from `DateTime` or `Stopwatch`.
- Seed any random numbers your game logic uses.
- Wait with `RunUntil` or `AdvanceTicks`, never with `Task.Delay`.

## Testing a Unity scene

A play-mode test can hand its scene's `CoreManager` to the network, as the server, the host or a client. Its loop and clock move to the network, so your scene runs on simulated time beside the other peers, which are plain `CoreManager`s without GameObjects.

```csharp
[UnityTest]
public IEnumerator PlayerSpawnsOnTheClient()
{
    // The scene's transport manager has its automatic start turned off.
    CoreManager server = Object.FindAnyObjectByType<UnityCoreManager>().CoreManager;
    BridgeNetwork network = new(seed: 1234);

    yield return WaitFor(network.StartServerAsync(server));
    Task<CoreManager> clientTask = network.AddClientAsync();
    yield return WaitFor(clientTask);
    CoreManager client = clientTask.Result;

    network.SetConditions(client, NetworkRole.Server, NetworkConditions.PoorMobile);
    yield return network.RunUntilRoutine(() => client.TransportManager.IsClientStarted);
    yield return network.AdvanceTicksRoutine(60);

    yield return WaitFor(network.ShutdownAsync());
}
```

`WaitFor` stands for your own helper that yields until a `Task` completes.

- `AdvanceTicksRoutine`, `AdvanceMillisecondsRoutine` and `RunUntilRoutine` work like `AdvanceTicks`, `AdvanceMilliseconds` and `RunUntil`, but run each tick in its own Unity frame. Unity's frame time is set to the tick interval while they run, so animators, NavMesh agents, smoothing and your own `Update` methods keep pace with the network.
- Hand the scene's `CoreManager` over before anything starts it: turn off the transport manager's automatic start in the test scene.
- When the network shuts down, your scene's `CoreManager` keeps running until the scene unloads.
- To spawn one of your prefabs from a plain server for a Unity client, start a system with the prefab's id: `server.SystemManager.EnsureStartSystem(system, prefabId, isSceneObject: false)`.
- One peer per test can be a Unity scene for now. The others are plain `CoreManager`s.

## The transport also works on its own

`BridgeTransport` is a normal transport. Add it to any `CoreManager`, give the server and the clients the same port, and drive their loops yourself. Without a `BridgeNetwork` it runs on real time. Its `SetNetworkConditions(connection, conditions)`, `GetTraffic(connection)`, `DropNextPackets(connection, count)` and `StartOutage(connection, milliseconds)` work on one connection at a time.

## Keep a few tests on a real connection

The harness proves your game logic and the engine's behaviour exactly, but it does not open a real socket. Keep some end-to-end checks over Synapse for anything that depends on real sockets, the operating system or the network between machines. See [Network statistics](./network-statistics.md) for measuring a real connection.
