---
title: "The Synapse transport"
---

> **Using Unity?** See [Synapse Transport component](../../unity/transports/synapse-transport-component.md).

Synapse is Nucleus's production UDP transport. Every setting is a plain C# property or field you set before connecting.

## Add and connect it

```csharp
Synapse synapse = (Synapse)await transportManager.AddTransportAsync<Synapse>();
synapse.RemoteHost = IPAddress.Loopback;

await synapse.ConnectAsync(NetworkRole.Server);
await synapse.ConnectAsync(NetworkRole.Client);
```

- `RemoteHost` is the address the client dials. It defaults to `IPAddress.Loopback`; set it before `ConnectAsync(NetworkRole.Client)` to reach another machine. The server always binds every local address, so `RemoteHost` does not affect it.
- A host calls `ConnectAsync` on the same `Synapse` instance twice, once with `NetworkRole.Server` and once with `NetworkRole.Client`.
- `SetPort(ushort)` sets both `Configuration.Port`, which the server binds, and `RemotePort`, which the client dials.

## Configure it

`Synapse.Configuration` is the shared `Configuration` struct:

| Field | Default | Notes |
|---|---|---|
| `Port` | `0` | The server's listen port and the port the client connects to. The Unity component defaults it to `7777`; the engine does not. |
| `MaximumTransmissionUnit` | `1200` | Larger packets are split. |
| `ConnectedTimeoutSeconds` | `15` | How long a connection waits without hearing from the other side before it times out. Never less than one second. |
| `ConnectingTimeoutSeconds` | `10` | How long a client waits for the server to answer its connect before returning to `Disconnected`. Zero uses `ConnectedTimeoutSeconds`. Client only. |

Cap how many clients the server accepts with `synapse.SetMaximumConnections(uint)`. It sets `ServerConfiguration.MaximumConnections`, which is read-only to your code. Synapse accepts at most 4,096 connections, and the cap can only lower that: `ServerConfiguration.UnsetMaximumConnections` (`0`, the default) uses 4,096, and a higher number is lowered to 4,096 with a warning. The cap applies the next time the server starts. A client over the cap gets no answer, so it gives up as it would on a server that never replied.

## Finding out why a connection dropped

A `Disconnected` connection carries no reason. Subscribe to `ViolationObserved` on the `Synapse` transport; it is raised for every violation the socket layer reports, just before the connection is reported `Disconnected`.

```csharp
using SynapseSocket.Core.Events;

Synapse synapse = (Synapse)await coreManager.TransportManager.AddTransportAsync<Synapse>();
synapse.ViolationObserved += OnViolationObserved;

void OnViolationObserved(Connection? connection, in ViolationEventArgs violationEventArgs)
{
    if (violationEventArgs.Reason is ViolationReason.Timeout or ViolationReason.ReliableExhausted)
    {
        // Record why this connection is about to drop.
    }
}
```

- `Reason`: `Timeout` when nothing was heard within `ConnectedTimeoutSeconds`, `ReliableExhausted` when a reliable message ran out of resends, `PeerDisconnect` when the other side disconnected, and the security reasons when a peer sends something malformed, oversized or too fast.
- `Action` is the response already decided. The event cannot change it.
- `connection` is the remote client on a server (still registered) and the server on a client. It is null for a sender that never connected.

The event is raised on the network loop thread. A handler must not block, stop the transport or disconnect anyone.

## Start and stop it

- `ConnectAsync(NetworkRole.Server)` starts listening for clients.
- `ConnectAsync(NetworkRole.Client)` connects the local client to `RemoteHost`.
- `DisconnectLocalConnectionAsync(NetworkRole)` disconnects the local server or client and closes its sockets.
- `DisconnectRemoteClientAsync(Connection)` disconnects one remote client from the server.
- `DeinitializeAsync()` disconnects every local connection and releases what initializing set up; the transport cannot connect again until it is added to a `TransportManager` again.

## Choose how a host pairs with itself

`HostPairing` sets how a host's server and client halves connect. Set it before the client connects.

- `HostPairing.EndPoint` (default): the halves talk over the socket like any remote pair, so a host exercises the same path a remote client does.
- `HostPairing.InProcess`: the halves are paired in process and never exchange a datagram. It applies only when the client dials a loopback address with its own server already running.

`IsLocalClientConnection(Connection)` reports whether a connection is the host's own client half. `IsOfflineTransport()` returns `false`, even under `HostPairing.InProcess`.

`Synapse.DatagramOverheadBytes` is the socket layer's largest per-datagram header, which comes out of the transmission unit.

## Stop forged data packets with the data session token

`DataSessionTokenEnabled` (default `false`) protects every data packet against forgery. With it on at both the server and the client, someone who is not on the network path between them cannot send data as a player, or end a player's link with a forged packet. A link uses it only when both ends have it on, so set it on the server and on every client, before each connects.

Turning it on costs bandwidth and CPU for every client:

- Every packet grows slightly in each direction, so a game that sends more packets pays more bandwidth.
- The server and each client do a little extra work on every packet they send and receive.

## Synapse does not encrypt traffic

Anyone who can see the packets on the way, such as another device on the same network, can read them, with or without the data session token. See [Anyone on the network path can read Synapse traffic](../diagnostics/securing-a-server.md#anyone-on-the-network-path-can-read-synapse-traffic) for transports that encrypt and for adding your own encryption.
