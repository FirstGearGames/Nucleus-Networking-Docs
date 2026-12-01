---
title: "Choosing What a Type Sends"
---

Attributes on the fields and properties of a networked type change what is sent for them. They work in any type Nucleus serializes for you, such as a struct held by a `NetworkMember<T0>` or a message. A type with a [hand-written serializer](./custom-serializers.md) ignores them.

| Attribute | Goes on | What it does |
|---|---|---|
| `[WriteIf]` | A field or property | Sends the member only while a bool or enum member holds the values given. |
| `[SkipIfDefault]` | A field or property | Sends the member only when it differs from its default, or from the value given. |
| `[OptionalGroup]` | A field or property | Sends the members that share a group name together, or none of them. |
| `[Accuracy]` | A float field or property | Sets the accuracy the member is sent at. |
| `[Compression]` | A field or property | Sets the compression level the member is sent at. |
| `[MaximumCount]` | A list, array or dictionary | Refuses a received collection that holds more elements. |
| `[WholeDelta]` | A class or struct | Sends the whole value whenever any of its members changes. |

All of them are in the `Nucleus.Serializers` namespace.

## Send a member only while another member says so

`[WriteIf]` names a bool or enum member with `nameof` and lists the values it must hold. While it does not, the member is not sent and peers hold its default.

```csharp
[NetworkType]
public struct AbilityState
{
    public AbilityKind Kind;
    public bool IsAimed;
    public AbilityTraits Traits; // A [Flags] enum.

    // Sent for a projectile or a beam.
    [WriteIf(nameof(Kind), AbilityKind.Projectile, AbilityKind.Beam)]
    public float Speed;

    // Sent for anything but a melee ability.
    [WriteIf(nameof(Kind), AbilityKind.Melee, Match = WriteIfMatch.None)]
    public float Range;

    // Sent while both flags are set.
    [WriteIf(nameof(Traits), AbilityTraits.Aimed, AbilityTraits.Charged, Match = WriteIfMatch.All)]
    public float Charge;

    // Sent while the ability is not aimed.
    [WriteIf(nameof(IsAimed), false)]
    public float HipFireSpread;
}
```

- `WriteIfMatch.Any` is the default. The member holds one of the values, or, on a `[Flags]` enum, any of the flags given is set.
- `WriteIfMatch.None` sends the member while none of the values match.
- `WriteIfMatch.All` sends the member while every flag given is set. Only a `[Flags]` enum can use it.
- A bool with no value given must be true. Give `false` to send the member while the bool is false.

## Stack conditions to require every one of them

Put several `[WriteIf]` attributes on one member to send it only while all of them hold.

```csharp
// Sent only for an aimed, charged beam.
[WriteIf(nameof(Kind), AbilityKind.Beam)]
[WriteIf(nameof(IsAimed))]
[WriteIf(nameof(Traits), AbilityTraits.Charged)]
public float BeamWidth;
```

## Declare the controlling member first

The member `[WriteIf]` names must be a bool or an enum, it must be declared before the member it controls, and it must not carry `[WriteIf]` itself. When one of these is not true, the build stops with a `SERIALIZERS000` error that names the member. See [Generator Errors and Warnings](./generator-diagnostics.md).

## Skip a member while it holds its usual value

```csharp
[SkipIfDefault]       // Usually zero.
public int BonusDamage;

[SkipIfDefault(100f)] // Usually full.
public float Health;
```

While the member holds that value it is not sent, and peers receive the value itself. `[SkipIfDefault]` can be placed on a member that also carries `[WriteIf]`.

## Group members that are set together

```csharp
[OptionalGroup("Aim")]
public float AimRight;

[OptionalGroup("Aim")]
public float AimUp;
```

The members of a group are sent together while any of them differs from its default, and together whenever any of them changes. Otherwise none of them is sent, and peers hold their defaults. The members of a group do not need to be declared next to each other. A grouped member cannot also carry `[WriteIf]` or `[SkipIfDefault]`.

## Set the accuracy or compression of one member

```csharp
[Compression(CompressionLevel.Uncompressed)]
public uint TemplateHash;

[Accuracy(0.1f)]
public float Stamina;
```

- `[Compression]` replaces the compression level for this member only. Use `CompressionLevel.Uncompressed` for a value spread over its whole range, such as a hash or a random identifier.
- `[Accuracy]` replaces the accuracy for this member only. The value keeps its full precision where you set it, peers receive it at the accuracy given, and a prediction is compared within that accuracy.

For what accuracy and compression level mean, see [Compression, Accuracy and Per-Type Registrations](./compression-accuracy-and-registrations.md).

## Cap the size of a collection a peer can send

```csharp
[MaximumCount(8)]
public List<int> ItemIds;
```

A list, array or dictionary received with more elements than the maximum is malformed data: the value is refused and the sender is reported, as for any other value that cannot be read. Your own peer can still send more, so check the count where you set it.

## Send a type whole when its members change together

```csharp
[NetworkType]
[WholeDelta]
public struct TimerState
{
    public uint EndTick;
    public uint RemainingTicks;
    public bool IsRunning;
}
```

Every change sends the whole value rather than only the members that changed. Use it for a type whose members change together, such as a timer that is started, paused and stopped as one value. The member attributes above still apply inside it.
