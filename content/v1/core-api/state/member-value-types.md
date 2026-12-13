---
title: "What a member can hold, and how to keep one off the wire"
---

## Use a value type, a string or a pooled class

A `NetworkMember<T0>` value must be one of:

- a value type;
- `string`;
- `NetworkString32`, `NetworkString64`, `NetworkString128` or `NetworkString256`, text held as a value type;
- a class implementing `IPoolResettable`. Any other class fails the build.

A class-typed member must be assigned before it is first sent, because `null` cannot be sent.

```csharp
private readonly NetworkMember<float> _health = new();
private readonly NetworkMember<MyPoolableClass> _payload = new();
```

Some types throw `NotImplementedException` when a member holding one sends a change, rather than replicating wrong: `Matrix4x4`, plain arrays, `NetworkSystemGroup`, `Channel` and `NetworkSystem`. For a type with no serializer, register one; see [Writing a Custom Serializer](../wire/custom-serializers.md).

## Send text without allocating

Receiving a `string` creates a new one each time. `NetworkString32`, `NetworkString64`, `NetworkString128` and `NetworkString256` hold up to that many UTF-8 bytes as a value type, so sending and receiving them allocates nothing. A larger capacity costs memory, not bandwidth. They also work as collection elements and dictionary keys.

```csharp
public readonly NetworkListMember<NetworkString32> Tags = new();

Tags.Add("red");                          // converts from a string
bool isRed = Tags[0] == "red";            // compares without allocating
int charCount = Tags[0].CopyTo(buffer);   // fills a char buffer without allocating
string text = Tags[0].ToString();         // allocates
```

Text longer than the capacity is cut at the last whole character that fits, and an error is logged. ASCII text takes one byte a character; other text takes two to four.

## Automatic pooling for class values

Automatic pooling is on by default: `MemberOptions.AutomaticPooling` is part of `MemberOptionPresets.Default`. A class-typed `IPoolResettable` value is returned to its pool when the member drops it from its history, and incoming instances are rented from `ResettableObjectPool<T0>` instead of allocated. Rent the instances you assign from `ResettableObjectPool<T0>`, and never keep or change one after assigning it. To keep the instances yourself, build the member with `MemberOptionPresets.PoolingDisabled`.

A struct is never pooled. If a class has no pool returner registered (check `NetworkTypePoolReturner<T0>.IsRegistered`), an error is logged once at spawn.

Pool only flat objects. A nested class-typed field inside a pooled `T0` can end up shared between instances.

## Keep a member off the wire with NetworkIgnore

`[NetworkIgnore]` (`Nucleus.Serializers`) keeps a member off the wire but still saves it. Put it on a `NetworkMemberBase` field to exclude that member, or on a `NetworkComponent` to exclude every member it declares.

```csharp
[NetworkIgnore]
private readonly NetworkListMember<ItemStack> _containerContents = new();

[NetworkIgnore]
private readonly NetworkMember<bool> _isModerationFlagged = new();
```

Use it for data that must survive a restart without going to every observer, such as a container's contents or a moderation flag. What happens:

- **The member is never sent.** No send interval or transmission mode applies, and a tick where only ignored members changed sends nothing. `NetworkComponent.OnMembersChanged` still fires under `MemberChangeDirection.Write` on the peer that changed it, so server code can react normally.
- **Each peer keeps its own value.** This holds on clients too: what a client writes stays on that client. When only the server writes it, reading it on a client returns the type's default, not the server's value.
- **A peer promoted to server by adoption holds those defaults too.** Saving from it writes the defaults over what the store held.

For the opposite, keeping a member out of saves but still replicating it, see [Choosing what a save keeps](../scenes/world-state-ignore.md).
