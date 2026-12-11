---
title: "What the server trusts"
---

## Observation gates everything

Every member write and every remote call is first checked for whether the sending connection observes the system. A connection that does not observe it is rejected, whatever `MemberWriteAccess` or `RpcSendAccess` says, so a client cannot reach a system by guessing its id.

Next, the system's controller may always write to it or call it. Any other observer is admitted only when the access in force is `AnyClient`.

## Access values are hints, not grants

The server re-checks every incoming write and call against its own copy of the access. What a client is told about access only saves an honest client from sending something the server would refuse. Forging or ignoring it gains nothing.

## The sender is the connection, not the payload

An id a client writes into a payload is only a claim. The sender a handler is given is the `Connection` the transport resolved for that packet, such as `RpcContext.SenderConnection` for a call. A call the server relays to other observers still names its original sender, and a call arriving from a client is always attributed to that client, so a client cannot pose as another client.

## Connections are not players

`Connection.RemoteAddress` is observed by the server, so it can be part of an identity check, but several clients behind one NAT share an address.

`Connection.Id` is assigned per session and reused once a connection is gone. Every client is told every other client's `Connection.Id`, so never use one as a secret, such as a password or a join code. To recognize a player across reconnects, key on `Connection.Identity`, which your authenticator sets on approval. Matching a returning `Identity` to what it owned before is up to your game.

## Arbitration is not a security boundary

`MemberWriteAccess.AnyClient` lets every observer set a system's members, and arbitration picks which of several simultaneous writes wins. The pick is arbitrary but stable, and a client that keeps reconnecting to change its connection id can farm a favorable result. Arbitration does not decide whether a write should have been allowed. Where winning matters, put your own arbiter in game code on top of the access check.

This applies in both editions. In Free each such write is a request, and requests from several clients are arbitrated the same way.

## A controller's movement is taken as sent

`TransformComponent` takes the position, rotation and scale its controlling client writes, so a modified client can put its object anywhere. When movement must be fair, simulate it in `PredictionRole.Validate` members, whose values the server works out for itself, or check the movement on the server. See [Predicted members and prediction history](../control/prediction-history-and-predicted-members.md).

## A client can read everything it is sent

A modified client can read every value the server sends it, whether or not your game shows it, such as the position of an enemy behind a wall. To keep something from a client, never send it:

- Cull the object for that client with an interest condition on `InterestEffect.Spawn`, such as `ControllerOnlyInterestCondition` for an object only its controller may see, like a hand of cards. Stopping the object with an unmet `InterestEffect.Start` is not enough, because the client keeps it with the last values it was sent. See [Stopping versus culling](../interest/stopping-versus-culling.md).
- Keep a value only the server needs off the network with `[ReplicationIgnore]`. See [Keeping a member off the network](../state/member-value-types.md#keep-a-member-off-the-wire-with-replicationignore).

## Synapse does not encrypt traffic

Anyone on the network path can read it. [Securing a server](./securing-a-server.md#anyone-on-the-network-path-can-read-synapse-traffic) lists the transports that encrypt and how to add your own encryption.

## A shooter's view is bounded, not trusted

Lag compensation (Pro) judges a shot against the moment the client says its screen was showing. A view older than `MaximumRewindMilliseconds`, or newer than anything the server has recorded, is clamped into range, still judged, and raises `LagCompensationViewClampedViolation` (ignored by default). Within the window a client can name any moment, so the window is the limit on how far a shooter is favored.

The ray is the client's claim too. Clip it at walls on the server against the present-time scene, and refuse an origin far from where the server has the shooter; see [Judging a shot with rewound queries](../lag-compensation/rewound-queries.md). The queries test the ray only against hitboxes from the server's own history. See [The rewind window and the view clamp](../lag-compensation/the-rewind-window.md).

## Enforcement only happens on the server

Every check above runs on the server's copy of the system. A client can run the same check for prediction or UI, but a verdict reached on a client, such as a kick or a write it declines to send, enforces nothing.
