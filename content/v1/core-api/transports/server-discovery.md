---
title: "Server discovery"
---

> **Using Unity?** See [Finding servers on the local network](../../unity/transports/finding-servers-on-the-local-network.md).

`TransportManager.Discovery` lets a server be found on the local network and lets a client list the servers it finds, so a player can join without typing an address. It works with any transport and finds servers on the same local network only.

## Turn it on

1. Give both sides the same port and application key.
2. On the server, answer whenever the server runs.
3. On the client, look for servers whenever it is neither a server nor connected.

```csharp
ServerDiscovery discovery = coreManager.TransportManager.Discovery;
discovery.ApplicationKey = "MyGame 1.0";

discovery.SetAutomaticAnsweringEnabled(true);   // on the server
discovery.SetAutomaticScanningEnabled(true);    // on the client
```

A client lists a running server within about a second. Call these on the network loop thread, where every discovery event is raised too.

## Set the options

| Member | Default | Description |
|---|---|---|
| `ScanPort` | `ServerDiscovery.DefaultScanPort` (`7790`) | The port discovery uses, separate from the transport's port. Both sides must use the same one. |
| `ApplicationKey` | empty | Only servers with the same key are found. Put a version in it to keep builds that cannot play together apart. It is not a password. |
| `ServerPort` | `ServerDiscovery.UnsetServerPort` (`0`) | The port clients are told to connect on. `0` tells them the port of your first transport. |
| `MaximumAnswersPerSecond` | `100` | How many requests the server answers each second. `0` answers all of them. |
| `ScanIntervalMilliseconds` | `1000` | How often a client looks for servers. |
| `ServerTimeoutMilliseconds` | `4000` | How long a server can stay silent before it leaves the list. |

Each option is read when answering or scanning starts.

## Start and stop it yourself

Leave the automatic options off and call these instead:

- `EnsureStartAnswering()` starts answering, and `StopAnswering()` stops and tells every client that recently looked that this server has gone.
- `EnsureStartScanning()` starts looking for servers, and `StopScanning()` stops and empties the list.
- `ScanNow()` looks again at once.

`IsAnswering` and `IsScanning` say what is running. The start methods return `false` and log the reason when the port cannot be opened.

## Read the servers it finds

`DiscoveredServers` lists every server found, and three events report changes:

```csharp
discovery.ServerDiscovered += server => Console.WriteLine($"Found {server.Address}:{server.Port}");
discovery.ServerDetailsChanged += server => Console.WriteLine($"{server.Address} changed its details");
discovery.ServerRemoved += (server, serverLossReason) => Console.WriteLine($"{server.Address} left: {serverLossReason}");
```

- `Address` and `Port` on a `DiscoveredServer` are what to connect to.
- `ServerRemoveReason.AnsweringStopped` means the server stopped normally, `Expired` means it was silent for `ServerTimeoutMilliseconds`, and `ScanningStopped` means this peer stopped looking.
- Copy what you need from a `DiscoveredServer` instead of keeping it, because it is reused once `ServerRemoved` has been raised.

## Send a name, map or player count

```csharp
// On the server, as often as the details change.
discovery.SetServerDetails(new LobbyDetails { Name = "Harbour", PlayerCount = 3 });

// On the client.
if (server.TryReadDetails(out LobbyDetails lobbyDetails))
    Console.WriteLine($"{lobbyDetails.Name}: {lobbyDetails.PlayerCount} playing");
```

The details can be any `[NetworkType]` type or a string, up to `ServerDiscovery.MaximumServerDetailsBytes` (1024 bytes). `ClearServerDetails()` removes them. `TryReadDetails` returns `false` when a server sent no details, or details that do not read as the type you asked for.

## Know its limits

- **It only sees the local network.** Use a server list or a relay for players over the internet.
- **Some networks hide devices from each other.** Guest Wi-Fi and some office networks do; connect by address there.
- **It does not run in a browser.** A WebGL build cannot use it.
