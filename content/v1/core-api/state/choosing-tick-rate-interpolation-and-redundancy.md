---
title: "Choosing tick rate, interpolation and redundancy"
---

Three settings decide how fresh, smooth and loss-proof your game feels: the tick rate, `StateInterpolationTicks` and `GlobalRedundancy`. Start from the row for your kind of game, then adjust it with the sections below.

| Kind of game | Tick rate | `StateInterpolationTicks` | `GlobalRedundancy` |
|---|---|---|---|
| Turn-based, card or board game | 10 | 2 | 0 |
| MMO, large shared world or strategy game with many units | 20 | 2 | 0 |
| Co-op, survival or RPG | 30 | 2 | 0 |
| Action, sports or party game | 30 | 2 | 1 |
| Racing game | 60 | 2 | 1 |
| Competitive shooter | 60 | 2 | 1 |
| Fighting game | 60 | 2 | 2 |

- If most of your players are on mobile networks, add 1 to `StateInterpolationTicks` and set `GlobalRedundancy` to at least 1.
- Leave `AdditionalClientRedundancy` at its default of 2 for every kind of game.

## The tick rate sets how often the game updates

The tick rate is how many times per second Nucleus runs your game logic and sends updates. The default is 30, and the range is 5 to 128.

- Raise it when players react to each other within fractions of a second, such as when aiming, dodging or racing. Updates arrive sooner and closer together.
- Lower it when the world is large or slow-moving. Bandwidth and server CPU grow with the tick rate, so a world with many moving objects pays for every extra tick.
- Use the same tick rate on the server and on every client.

## StateInterpolationTicks trades a little delay for smoothness

`StateInterpolationTicks` is how many ticks a peer holds each received update before applying it. The default is 2.

- Keep 2 for almost every game. It absorbs an update that arrives late or out of order without a visible stutter.
- Each tick adds `1000 / tick rate` milliseconds of delay to what players see of each other: 2 ticks is about 67 ms at 30 ticks per second, and about 33 ms at 60.
- Raise it to 3 or 4 if other players' objects stutter for people on Wi-Fi or mobile networks.
- Lower it only when the delay matters more to you than smoothness. A lower value shows more of the network's unevenness as stutter.

## GlobalRedundancy hides lost updates at a bandwidth cost

`GlobalRedundancy` sends each update again on the following ticks, so a lost update is usually replaced before anyone sees the gap. The default is 0. Nucleus still repairs lost updates without it, only later.

- Each step costs about one more copy of your replicated state: 1 roughly doubles that bandwidth, and 2 roughly triples it.
- Use 1 when a lost update would be visible, such as on a fast-moving player or car, and your world is small enough to afford it.
- Use 2 when a single missed update matters, such as in a fighting game.
- Keep 0 in large worlds, where the extra copies multiply across every object.
- Keep it at or below `StateInterpolationTicks`. The server never sends more copies than that.

Redundancy only works when your transport sends state unreliably. See [Retention, redundancy and recovery](./retention-redundancy-and-recovery.md).

## Set the values

In Unity:

1. Open the Nucleus window (**Tools > Nucleus**) and set **Tick Rate** in the **Session** section of the **Setup** tab.
2. Select the GameObject with `UnityCoreManager` and add `UnitySystemManager` if it is not there.
3. Set **State Interpolation Ticks** and **Global Redundancy** in the **Replication** section of `UnitySystemManager`.

In code, set them before you connect:

```csharp
CoreManager coreManager = new(tickRate: 60);
coreManager.SystemManager.StateInterpolationTicks = 2;
coreManager.SystemManager.GlobalRedundancy = 1;
```

## Check the values on a bad connection

1. Simulate the connection your players have, for example 100 ms of latency, 20 ms of jitter and 2 percent loss. See [Simulating a bad connection in the editor](../../unity/transports/simulating-bad-connections-unity.md) or [Simulating latency, jitter and loss](../transports/simulating-bad-connections.md).
2. Play as a client and watch other players' objects.
3. If they stutter, raise `StateInterpolationTicks` or `GlobalRedundancy` one step and try again.

When the values suit your game, other players' objects move smoothly under the simulated loss.
