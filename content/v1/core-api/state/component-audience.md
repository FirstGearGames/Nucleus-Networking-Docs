---
title: "Choosing who a component is sent to"
---

## Every component layer has an audience

A component's members are sent to every client that observes its object, unless you say otherwise. Each class in a component's inheritance chain is a layer, and each layer has its own `ComponentAudience`:

| Audience | The controlling client | Every other observer |
| --- | --- | --- |
| `Observers` (default) | Receives it | Receives it |
| `ControllerOnly` | Receives it | Does not receive it |
| `ObserversExceptController` | Does not receive it | Receives it |

Use `ControllerOnly` for values only the controlling player should have, such as ammo in reserve, cooldowns or the details of an inventory. Use `ObserversExceptController` for values the controlling player works out for itself while everyone else follows the server, such as a cosmetic aim direction the controlling client drives from its own input.

## Declare the audience with [Audience]

Put `[Audience]` on the class that declares the members. A class without it reaches every observer, and the attribute applies only to the members that class declares, never to those of its base or derived classes:

```csharp
public partial class MovementComponent : NetworkComponent
{
    // Every observer receives these.
    public readonly NetworkMember<Vector3> Velocity = new();
}

[Audience(ComponentAudience.ControllerOnly)]
public partial class MovementTuningComponent : MovementComponent
{
    // Only the controlling client receives these.
    public readonly NetworkMember<float> Stamina = new();
}

[Audience(ComponentAudience.ObserversExceptController)]
public partial class MovementDisplayComponent : MovementTuningComponent
{
    // Every observer except the controlling client receives these.
    public readonly NetworkMember<float> Lean = new();
}
```

A collection member follows its class's audience too, the same as a `NetworkMember<T0>`.

## The server can change an audience at any time

```csharp
public void SetAudience(ComponentAudience audience);
public void SetAudience<T0>(ComponentAudience audience) where T0 : NetworkComponent;
```

`SetAudience` changes the class the component was created as, and `SetAudience<T0>` changes the class `T0` in its inheritance chain. Read them back with `Audience` and `GetAudience<T0>()`.

- A change made before the object spawns is sent with the spawn.
- A change made after the object spawns sends every observer the whole component again, so use it for a change of mode, not for a value you change every few ticks.
- Setting the audience a class already has does nothing.
- Both setters are server-only. A client calling either is refused with an error.

## A player is told nothing about members it is not sent

A client that does not receive a class's members is not sent their values, and is not told that they changed. On a tick when only those members changed, it receives nothing for the object at all. It keeps the values it last received, or the values the members were constructed with if it never received any.

Other players can still tell that the object has the component, because the component is part of the object they spawn. To hide the object itself, show it only to its controller with `ControllerOnlyInterestCondition`. See [Registering interest conditions](../interest/registering-interest-conditions.md).

## Control changing hands is handled for you

- A client that loses control is sent the `ObserversExceptController` members it missed while it was in control.
- A client that gains control stops receiving `ObserversExceptController` members and keeps the values it last had.
- An object no client controls sends `ObserversExceptController` members to every client.

## A controlling client can still write its own copy

A controlling client that is allowed to write a member of an `ObserversExceptController` class can set it. The server takes the value and sends it on to every other observer, and never corrects the controlling client, which keeps its own value. See [Letting clients set members](./state-write-access.md).

## Predicted members cannot go in an ObserversExceptController class

A `PredictionRole.Predict` or `PredictionRole.Validate` member needs the server's values on the controlling client, so an `ObserversExceptController` class may not hold one. Such a class is refused with an error naming the member, and its members reach every observer instead. A server change to `ObserversExceptController` on such a class is refused the same way.

## Host migration and a host's own client receive everything

- While host migration is enabled, every observer receives every class, so whichever client becomes the new host already holds the whole object.
- A host's own client shares the server's objects and reads nothing off the network, so an audience only decides what goes to remote clients.
