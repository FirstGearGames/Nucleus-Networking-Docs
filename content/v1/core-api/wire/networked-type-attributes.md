---
title: "Networked Type Attributes"
---

Most code needs none of these attributes. A type reached through a `NetworkMember<T0>` field is serialized automatically, and a member on a `NetworkComponent` is networked by default.

## [NetworkType] makes the generator serialize a type it cannot otherwise find

Applies to a class, struct, enum or interface. Use it only for a type nothing reaches through a `NetworkMember<T0>` field, such as one that is only boxed or reflected into. It also marks the structs described in [Reaching Types You Cannot Annotate](./external-network-types.md).

On a class that is not sealed, or on an interface, it also lets a field of that type hold any subclass marked `[NetworkType]`; see [Sending Subclasses Through a Base Type](./sending-subclasses.md).

## [NetworkIgnore] keeps a value off the network

On a field or property of a networked type, the generator skips it and produces no code for it, so it is neither sent nor saved.

On a `NetworkMemberBase` field, or on a whole `NetworkComponent` class to cover every member it declares, the member stays local to each peer. Saving is unaffected; [`[WorldStateIgnore]`](../scenes/world-state-ignore.md) is the opposite, keeping a member out of a saved world while still replicating it.

- Each peer keeps its own value, clients included. When only the server writes it, other peers hold the constructed default.
- A peer promoted to server by adoption never received the old server's values. It holds its own, and saving from it writes those over what the store held. Server-only values do not survive a handover.

## Field attributes choose what a type sends

`[WriteIf]`, `[SkipIfDefault]`, `[OptionalGroup]`, `[Accuracy]`, `[Compression]`, `[RelativeTo]` and `[WholeDelta]` change what is sent for the fields of a type. See [Choosing What a Type Sends](./field-serialization-attributes.md).

## [NetworkBundle(ushort)] sets an assembly's bundle id

```csharp
[assembly: NetworkBundle(1)]
```

The main bundle defaults to `0` when the attribute is absent. Every other assembly with networked types declares its own unique id exactly once. See [Type Identity on the Wire: Bundles and the Registry](./type-identity-and-bundles.md).

## Serializer attributes mark hand-written serializers

`[DefaultWriter]`, `[DefaultReader]`, `[DefaultDeltaWriter]` and `[DefaultDeltaReader]` derive from `SerializerAttribute`. See [Writing a Custom Serializer](./custom-serializers.md).

## Some attributes do not exist

`[NetworkTypeContainer]`, `[NetworkAccuracy(float)]`, `[NetworkSerializeMode(CompressionLevel)]` and `[NetworkExcludeCount]` do not exist in Nucleus. Accuracy and compression level for a whole member are `NetworkMember<T0>` constructor arguments, for example `new NetworkMember<float>(CompressionLevel.Aggressive, accuracy: 0.01f)`. For one field of a type, use `[Accuracy]` and `[Compression]`.
