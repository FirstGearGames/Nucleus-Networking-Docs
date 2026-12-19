---
title: "Reconciliation and replay"
---

> **Using Unity?** See [Replaying a correction in Unity](../../unity/control/reconcile-in-unity.md).

A client that predicts a system reconciles when a value the server sends differs from its own prediction for that tick. The server also orders a reconcile when it re-anchors a stalled client, and when game code calls `SendReconcile`. The engine then restores the client's world to the server's values as of one tick, replays every tick since through the same fixed updates that produced them, and reports what changed. You write the simulation once; you do not write the replay.

## What happens in one reconcile

1. **Detect, on `LateStateUpdate`.** A client predicting a system records its own [compare](./prediction-history-and-predicted-members.md#a-client-that-predicts-compares-the-servers-values-itself) of the server's values. A reconcile the server ordered is recorded against the echoed client state tick as `MismatchReason.ReconcileSent`. From then on, the server values to restore are fixed, so remote calls and `LateStateUpdate` callbacks that run before the `Reconcile` step cannot move them.
2. **Restore, at the head of the `Reconcile` step,** before its callbacks. The start tick, the earliest tick any member recorded, is one tick for the whole world. Every predicted member of every system this client predicts takes its server value, its later history is cleared, and its value before the restore is kept as its pre-rewind value. A member the server has sent nothing for yet keeps its own history, rewound to the same tick. Systems this client does not control are held at their server values. `ReplayReport` lists the members whose restored value differs from what this client held for the start tick.
3. **`ReconcileApplied`** is raised with the start tick on each restored system, in system Id order.
4. **Replay.** `ReplayStarting` is raised on every system the replay covers. Then, for each tick from the start tick plus one to the live tick minus one, every restored system runs its early fixed update and then its late one as `SimulationType.Replayed`, in system Id order.
5. **Report.** Held systems return to their latest values. Each predicted member the replay moved away from its pre-rewind value is added to `ReplayReport.Corrections` and raises `OnMembersChanged` with `MemberChangeDirection.Correction`. Then `ReplayCompleted` is raised on every system that raised `ReplayStarting`.
6. **Continue, on `EarlyFixedUpdate`.** The live tick runs as `SimulationType.Forward` from the corrected state.

A reconcile covers the whole world, once per inbound pass. Members or systems that diverge in the same pass are restored to the same tick and replayed together, so one divergence costs one replay.

## The engine replays your fixed updates

The engine replays a system's fixed updates when something simulates it: a component that overrides one of them, or a callback registered with `NetworkSystem.RegisterSimulationCallback`:

```csharp
// On NetworkComponent:
protected virtual void OnEarlyFixedUpdate(StepDelta stepDelta, SimulationContext simulationContext) { }
protected virtual void OnLateFixedUpdate(StepDelta stepDelta, SimulationContext simulationContext) { }

// Or registered per system with NetworkSystem.RegisterSimulationCallback:
public interface INetworkSimulationCallback
{
    void OnSimulationStep(NetworkLoopSteps networkLoopStep, StepDelta stepDelta, SimulationContext simulationContext);
}
```

Within a system, components and callbacks run as one sequence, lowest simulation order first:

- Set a component's order with `NetworkComponent.SimulationOrder`. A component type that should always run earlier or later overrides `DefaultSimulationOrder`.
- Set a callback's order with the `simulationOrder` argument of `RegisterSimulationCallback`. Registering the same callback again changes its order, and registering it with `NetworkSystem.DefaultSimulationOrder` puts it back.
- Everything starts on `NetworkSystem.DefaultSimulationOrder`, which is 0. On the same order, components run first in component order, then callbacks in the order they were first registered.
- The order is never sent, so set it the same on every peer, or the server and a predicting client run the steps in a different order.

`UnregisterSimulationCallback` removes a callback. A raw `INetworkLoopStepCallback` runs once per loop tick and is never replayed.

| Peer | System | How the fixed updates run |
| --- | --- | --- |
| Server or host | Driven by a remote client through client state | `Forward`, once per server tick on one of the client's ticks, after its client state is validated, or as a step missing its client state when that tick's did not arrive |
| Server or host | Controlled by the server, by the host's own client half, or by a client that sends no client state | `Forward`, once per tick |
| Controlling client | Its own system | `Forward` once per live tick, and `Replayed` once per tick a reconcile replays |
| Observing client with `ObserverPredictionEnabled` | Another client's system | As the controlling client |
| Any other client | A system it does not control | `None`, once per loop tick; nothing is simulated |

`NetworkSystem.IsSimulatedOnControllerTicks` is true on the server for a system run on its client's ticks. A replayed step, and the server's step for a tick of a client's client state, is not a real frame, so its `VariableDeltaMilliseconds`, `FixedDeltaMilliseconds` and `NormalizedDeltaMilliseconds` are one tick interval and `MillisecondsSinceLastFixedUpdate` is 0.

## The simulation context

Each fixed update receives a `SimulationContext`, a read-only struct describing the step:

| Field | Meaning |
| --- | --- |
| `Type` | `SimulationType.Forward` the first time a tick is simulated, `Replayed` for a past tick simulated again during a reconcile, `None` on a peer that does not simulate the system. |
| `RemoteTick` | The other end's tick the step pairs with. On the server, for a system a client drives, the controller's tick whose client state is being simulated. On a client, the server tick of the state it applied. `NetworkLoopManager.UnsetTick` when there is none: on the server for a system no client drives, and on a client before any state has arrived. |
| `IsRemoteTickEstimated` | True when `RemoteTick` was inferred rather than arriving with the data. On the server, for a client tick whose client state did not arrive, it is the tick the server assumed. On a client, for a tick no state was applied on (every replayed tick included), it is the newest server tick applied, carried on one tick per local tick. |

Time everything by `StepDelta.Tick`, the local tick being simulated. On the server that is the server's own tick, even for a step that runs one of the client's ticks. On the server, `RemoteTick` is a number the client chose: use it to pair what the server did with what the client logged, never for a cooldown, a timeout or any other timing.

```csharp
protected override void OnEarlyFixedUpdate(StepDelta stepDelta, SimulationContext simulationContext)
{
    if (simulationContext.Type is not SimulationType.Forward || !CoreManager.TransportManager.IsServerStarted)
        return;

    // Pair the server's step with the client's tick in a log line; time anything by stepDelta.Tick.
    if (stepDelta.IsClientStateMissing)
        System.Console.WriteLine($"Server tick {stepDelta.Tick} ran client tick {simulationContext.RemoteTick} without its client state.");
}
```

## Write the simulation once for every pass

```csharp
using System.Numerics;
using Nucleus.Components;
using Nucleus.Managers.NetworkLoop;
using Nucleus.Systems;

public partial class MoverComponent : NetworkComponent
{
    // Client state: what the player asked for this tick.
    public readonly NetworkMember<Vector2> Direction = new(role: PredictionRole.Predict);
    // The result every peer computes. A predicting client compares it with the server's.
    public readonly NetworkMember<Vector3> Position = new(role: PredictionRole.Validate, accuracy: 0.01f);

    // Set by the game from the device on the controlling client.
    public Vector2 IntendedDirection;

    private const float Speed = 5f;

    protected override void OnEarlyFixedUpdate(StepDelta stepDelta, SimulationContext simulationContext)
    {
        // A client watching a system it does not control: nothing to simulate.
        if (simulationContext.Type is SimulationType.None)
            return;

        // The controlling peer's live tick: this becomes the tick's client state. A replay reads the recorded client state instead.
        if (simulationContext.Type is SimulationType.Forward && NetworkSystem.IsController(ControllerType.AnyController))
            Direction.Value = IntendedDirection;

        // The server's step for a tick whose client state never arrived: carry the last tick's instead of the defaults.
        if (stepDelta.IsClientStateMissing)
            TryCarryForwardLastState(isEveryMemberCarried: true);

        // The live tick, the server's run of each client tick, and every replayed tick all compute here.
        Position.Value += new Vector3(Direction.Value.X, 0f, Direction.Value.Y) * (Speed / CoreManager.NetworkLoopManager.TickRate);
    }
}
```

- Write the client state on the live tick only, before the step reads it. Every other pass reads the `Predict` member, which a replay points at the tick it replays.
- Step by the fixed tick, never by frame time, so every pass of a tick computes the same value.

## Each kind of member behaves differently in a replayed tick

- `Validate` members write the replayed tick's value, and each replayed tick becomes the member's newest, so `Value` reads the last tick replayed and the next live write lands after it.
- `Predict` members read the client state recorded for the replayed tick.
- Replicated members keep their live value; writes to them land on the live value.
- Systems this client does not control read the server values that arrived with the start tick, unless the [hold radius](#holding-only-the-systems-near-a-replay) leaves them out.
- The core steps no physics itself. `SystemManager.ReplayEarlyFixedUpdated` is raised between the early and late fixed update of each replayed tick, so an integration can step its physics world there. The Unity integration does, so a body predicted through its `ValidatedRigidbody` replays.

`NetworkLoopManager.SimulationType` is the pass running now (`None` outside a simulate step), mirrored as `NetworkSystem.SimulationType`. `NetworkLoopManager.ReplayTick` is the replayed tick during a replay and `NetworkLoopManager.UnsetTick` otherwise. `SimulationTick` is the replayed tick during a replay and `Tick` otherwise; `Tick` stays the live tick throughout. `NetworkSystem.IsPredicting` is true on the clients that replay a system (its controller, or an observer predicting it) while it has a predicted member.

## The engine refuses side effects during a replay

A replay re-runs every tick since the start tick, so anything with an effect outside the simulation would happen again. While a replayed tick runs, these calls are refused, logging once per kind of call:

- `TrySendRpc` returns false, and `Connection.SendMessage<T0>` sends nothing.
- `EnsureStartSystem` and `EnsureStopSystem` on a client refuse with `PredictedSpawnRefusal.Replaying`.
- Writes to collection members and reference members change nothing.
- `NetworkAnimator.SetTrigger`, `ResetTrigger`, `CrossFade` and `Play` do nothing.

Play one-shot effects (sounds, particles, an RPC to the server) on `SimulationType.Forward` only.

## Read what the reconcile changed

```csharp
public event ReplayStartingHandler? ReplayStarting;
public event ReplayCompletedHandler? ReplayCompleted;
public delegate void ReplayStartingHandler(ReplayReport replayReport);
public delegate void ReplayCompletedHandler(ReplayReport replayReport);

public ReplayReport ReplayReport { get; }
```

`NetworkSystem.ReplayReport` describes the latest reconcile on the system. One instance per system is reused by every reconcile, so read it while the reconcile it describes is current:

| Member | Meaning |
| --- | --- |
| `RewoundTick` | The tick the world was restored to. The replay re-runs the ticks after it. |
| `EndTick` | The last tick the replay re-runs: the live tick less one. |
| `IsReplaySkipped` | True when the replay would have run longer than `SystemManager.MaximumReplayTicks`, so the server's values stand at `RewoundTick` without one. |
| `Mismatches` | The cause: each `PredictionMismatch` (`Member`, `MemberName`, `Reason`) whose value at `RewoundTick` differed from this client's. Empty on a system restored only because another one diverged. |
| `Corrections` | The effect: each `PredictionCorrection` (`Member`, `MemberName`) whose present the replay moved. Filled before `ReplayCompleted`. |

`MismatchReason` is `ValueDiffered` (the server's value differed), `HistoryMissing` (the history no longer reached the tick), `FullDiffered` (the first values received, or a resend after loss, that differed) or `ReconcileSent` (a reconcile the server sent). A held system's report names the start tick and lists no mismatches.

Inside a handler, `NetworkMember<T0>.TryGetMismatchValues(out predictedValue, out serverValue)` gives both values at the start tick and `TryGetPreRewindValue(out value)` gives the value that was on screen, both until the next tick advance. A correction reaches components through `OnMembersChanged`, so a replay that took back a jump can cancel its effects:

```csharp
public override void OnMembersChanged(ulong memberFlags, MemberChangeDirection memberChangeDirection)
{
    if (memberChangeDirection != MemberChangeDirection.Correction)
        return;

    if ((memberFlags & (ulong)MovementComponentFlags.JumpCount) != 0 && JumpCount.TryGetPreRewindValue(out ushort shownJumpCount) && JumpCount.Value < shownJumpCount)
        CancelJumpEffects();
}
```

On the controlling client each system also counts `ReconcileCount`, `ReplayedTickCount` and `LastReplayTickCount` since it was rented, and `GetMismatchCount(MismatchReason)` per cause. All of them stay at zero while predictions agree.

## Smooth a correction

For a physics body, a convergence follower can hide the visual jump a rewind produces by interpolating toward the corrected pose; see [PhysicsConvergence](../physics/physics-convergence.md).

## Limit how long a replay runs

```csharp
coreManager.SystemManager.MaximumReplayTicks = 30;
```

A reconcile whose replay would run longer lands the server's values at the start tick without replaying, and its report sets `IsReplaySkipped`. The default, `SystemManager.UnsetMaximumReplayTicks` (0), sets no limit.

## Systems this client does not control are held during a replay

A system controlled by the server or by another client takes its values from the server and is never compared or simulated on this client. It still takes part in a reconcile: from the restore, its predicted members read the server values that arrived with the start tick, and the controlled systems replay against it there. It raises `ReplayStarting` and `ReplayCompleted` with the replayed systems, so whatever shows it can be placed where the replay sees it and put back. Before `ReplayCompleted` it returns to its latest values, so a replay leaves no net change on it.

## Holding only the systems near a replay

In a crowded scene, set a radius so only systems near a restored system are held:

```csharp
coreManager.SystemManager.ReplayHoldRadius = 20f;
```

Distances are read through the interest position reader (`InterestManager.SetPositionReader`). A system whose position cannot be read is always held. The rest keep their latest values and raise no replay events. The default, `SystemManager.UnsetReplayHoldRadius`, holds every system, and so does a build without distance interest.

## Predicting another client's object

A client can predict a system another client controls instead of holding it. Opt in per system on that client:

```csharp
observedSystem.ObserverPredictionEnabled = true;
```

- Its fixed updates then run as `SimulationType.Forward` on every live tick, from the client state the server forwards, which lands on the local tick the server's echo names.
- On a live tick that client state has not arrived yet, so the step says `StepDelta.IsClientStateMissing`. Carry the last client state forward with `TryCarryForwardLastState`, as the server does.
- The observer compares the server's values for the `Validate` members with its prediction at its own echo, and a reconcile restores and replays the system with the ones the observer controls. Nothing new travels.
- A reconcile first runs the ticks whose client state has just arrived again, with that client state, and then takes the server's values. So a press the controller made on one of those ticks runs on the observer once, as it did on the server, and anything your fixed update shows for it, such as a shot or a sound, shows there too.
- The observer needs the server's echo of its own tick. A client that controls nothing still sends a small heartbeat five times a second for this, or every tick at a lower tick rate, so a spectator can predict other players too.

## Replay from ReconcileApplied yourself

`ReconcileApplied` is the low-level hook for a game that drives its own replay:

```csharp
public delegate void ReconcileAppliedHandler(uint rewoundTick);

public event ReconcileAppliedHandler? ReconcileApplied;
```

- It is raised at the head of the `Reconcile` step, after the restore, on each restored system in system Id order.
- `rewoundTick` is the start tick. The server's value there already includes that tick's client state, so replay from the tick after it.
- It is `NetworkLoopManager.UnsetTick` when the correction was a snap with no replay target: a reconcile the server sent that landed with no echo of the processed client state tick.
- A server correction of the controller's client state alone does not raise it. A `Predict` value the server changed lands in that tick's history and raises `OnMembersChanged` with `MemberChangeDirection.Correction` instead.

When something on the system overrides a fixed update or registers a simulation callback, the engine replays it after `ReconcileApplied`, so do not replay it a second time. A system nothing simulates is left to you. Replay it on the `Reconcile` step (an `INetworkLoopStepCallback` returning `NetworkLoopSteps.Reconcile`), bracketing every past tick in tick order:

```csharp
public void StartReplayTick(uint tick);
public void StopReplayTick();
```

1. For each tick from `rewoundTick + 1` up to the tick before the current one, call `StartReplayTick(tick)`, re-simulate, then call `StopReplayTick()`. Inside the bracket, `Validate` members write that tick's value, `Predict` members read its client state, and `NetworkLoopManager.SimulationType` reads `Replayed`, so the refusals above apply.
2. Apply the current tick's values normally.

A write to a predicted member outside the bracket lands on the live value and breaks the next compare with the server's values. Systems held for the reconcile stay held until the `Reconcile` step's callbacks have run.

## Force a correction with SendReconcile

```csharp
public void SendReconcile(Connection connection);
```

`SendReconcile` pushes a system's complete current state to one connection, rather than waiting for the client to find a difference. It is queued and sent to that connection at the end of the tick. Asking again for the same system and connection before then queues nothing more.

Only the server can call it. A client that tries is refused with a logged error, and nothing is queued.

Use it when a gameplay event invalidates the controller's prediction in a way its `Validate` members would not show: a teleport, a respawn, or a member change the client could not have predicted from its own client state. The engine also sends one itself when it re-anchors a stalled client.

On arrival it is recorded as `MismatchReason.ReconcileSent` and restores and replays like any other reconcile. The controller's `Predict` values for the start tick are replaced with the ones the server applied after validation, raising `OnMembersChanged` with `MemberChangeDirection.Correction` when they differ from its own.
