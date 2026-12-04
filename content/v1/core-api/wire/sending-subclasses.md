---
title: "Sending Subclasses Through a Base Type"
---

A field declared as a class or an interface can hold any subclass of it, or any class implementing it, and the peer receives that same subclass with all of its own fields. This works in a `NetworkMember<T0>`, a message, a call argument, and a field of another networked type.

## Mark the base and every subclass you send

1. Put `[NetworkType]` on the base class or interface.
2. Put `[NetworkType]` on every subclass you want to send through it.
3. Declare the member or field as the base type.

```csharp
[NetworkType]
public abstract class AbilityEffect : IPoolResettable
{
    public uint CasterId;

    public virtual void OnRent() { }
    public virtual void OnReturn() => CasterId = 0;
}

[NetworkType]
public sealed class Fireball : AbilityEffect
{
    public float Radius;
}

[NetworkType]
public sealed class HealPulse : AbilityEffect
{
    public float Amount;
}

public partial class CasterComponent : NetworkComponent
{
    // Holds a Fireball, a HealPulse or null.
    public readonly NetworkMember<AbilityEffect> CurrentEffect = new();
}
```

When it works, a peer reading `CurrentEffect.Value` gets a `Fireball` or a `HealPulse`, with `Radius` or `Amount` and the inherited `CasterId`.

The member owns each instance you assign to it and hands the one it replaces back to its pool, so rent a new instance for every change and never change one after assigning it. See [What a member can hold](../state/member-value-types.md).

## Send through an interface

An interface works the same way. Put `[NetworkType]` on the interface and on each class you send through it. The classes need no base class in common.

```csharp
[NetworkType]
public interface IImpact { }

[NetworkType]
public sealed class ArrowImpact : IImpact, IPoolResettable
{
    public byte PierceCount;

    public void OnRent() { }
    public void OnReturn() => PierceCount = 0;
}

[NetworkType]
public sealed class BlastImpact : IImpact, IPoolResettable
{
    public float Radius;

    public void OnRent() { }
    public void OnReturn() => Radius = 0f;
}
```

## Use a base type in a message or a call

A message or a call cannot itself be a base type, but a field inside it can.

```csharp
[NetworkType]
public struct ImpactRpc : IRpc
{
    public IImpact Impact;
}

// Sending: the call is written as it is sent, so the instance can go straight back.
BlastImpact blastImpact = ResettableObjectPool<BlastImpact>.Rent();
blastImpact.Radius = 1.2f;
networkSystem.TrySendRpc(RpcTarget.Observers, Channel.Reliable, new ImpactRpc { Impact = blastImpact });
ResettableObjectPool<BlastImpact>.Return(blastImpact);

// Receiving: check which class arrived.
private RpcRelayAction OnImpactReceived(in RpcContext rpcContext, ImpactRpc impactRpc)
{
    switch (impactRpc.Impact)
    {
        case ArrowImpact arrowImpact:
            // Use arrowImpact.PierceCount.
            break;
        case BlastImpact blastImpact:
            // Use blastImpact.Radius.
            break;
    }

    if (rpcContext.IsDeserialized)
        NetworkSubtypes<IImpact>.Return(impactRpc.Impact);

    return RpcRelayAction.Relay;
}
```

A peer that reads the call is handed the class rented from its pool, and nothing returns it for you. `NetworkSubtypes<T0>.Return` hands it back to the pool of whichever class it is. Return it only when `rpcContext.IsDeserialized` is true: a call the sender delivers to itself carries the sender's own instance.

## A subclass without the attribute is never sent

Only subclasses marked `[NetworkType]` can be sent as their base. Sending any other subclass in a field of the base type throws an `InvalidOperationException` at the send, so it never reaches a peer. A peer that receives a subclass this build does not know is treated as sending malformed data.

## Subclasses can live in other assemblies

A subclass can be declared in a different assembly from its base, such as an add-on extending a game's base class. Every assembly that declares networked types needs its own `[NetworkBundle]` Id; see [Type Identity on the Wire: Bundles and the Registry](./type-identity-and-bundles.md).

## Seal a class that nothing derives from

A class marked `[NetworkType]` that is not `sealed` is treated as a base that subclasses may be sent through. Mark a class `sealed` when nothing derives from it, so it is always sent as exactly that class.

## Check which subclass a client sent

A client can send any registered subclass in a field it is allowed to write. When the subclass matters, such as an effect only the server may create, check it in a write validator or in your message handler before acting on it. See [Judging and arbitrating client writes](../state/validating-client-writes.md).

## Some fields cannot hold subclasses

- A collection member, such as `NetworkListMember<T0>`, holds value types only, so it cannot hold a base class. Use a `NetworkMember<T0>` or a message instead.
- Only classes are sent through an interface. A struct implementing a `[NetworkType]` interface is not sent through a field of that interface.
- A generic class cannot be a base or a subclass that is sent this way.
