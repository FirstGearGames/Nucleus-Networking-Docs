---
title: "Finding servers on the local network"
components: "NetworkServerDiscovery"
---

> **Driving the core API directly?** See [Server discovery](../../core-api/transports/server-discovery.md).

`NetworkServerDiscovery` lists the servers running on your local network, so a player can pick one instead of typing an address. It finds servers on the same local network only, not over the internet.

## Add server discovery

1. Select the GameObject that holds `UnityCoreManager`.
2. Add the **Network Server Discovery** component.
3. Press Play in two editors, or run two builds on the same network.
4. Start a server or host in one of them.

The other one lists that server within about a second. Select the GameObject in that editor while playing, and the component's **Live** section shows the server's address and port.

With the default settings a server answers whenever it is running, and a peer that is neither a server nor a connected client keeps looking for servers. Nothing else is needed for the list to fill.

## Set the fields

| Field | Default | Description |
|---|---|---|
| Scan Port | `7790` | The port discovery uses, separate from the transport's port. Every build of your game must use the same one. |
| Application Key | empty | Only servers with the same key are found, which keeps different games, and versions that cannot play together, apart. Empty uses the product name. It is not a password. |
| Automatic Answering Enabled | on | The server answers while it runs, and tells every client it stopped as soon as it stops. |
| Automatic Server Port Enabled | on | Clients are told to connect on the port your transport listens on. Turn it off and set **Server Port** only when clients reach the server on another port, such as through a container's port mapping. |
| Maximum Answers Per Second | `100` | How many requests the server answers each second. `0` answers all of them. |
| Automatic Scanning Enabled | on | The peer looks for servers whenever it is neither a server nor a running client. It stops when a client starts connecting and resumes when that client stops. |
| Scan Interval Milliseconds | `1000` | How often the peer looks for servers. |
| Server Timeout Milliseconds | `4000` | How long a server can stay silent before it leaves the list. This is how a server that crashed or lost its network leaves; one that stops normally leaves at once. |

The fields are read when play starts.

## Show the servers and join one

Read the list from `Discovery.DiscoveredServers`, or react to its events:

```csharp
using Nucleus.Integrations.Unity.Managers.Transports;
using Nucleus.Integrations.Unity.Transports;
using Nucleus.Managers.Transports.Discovery;
using UnityEngine;

public class ServerList : MonoBehaviour
{
    [SerializeField]
    private NetworkServerDiscovery _networkServerDiscovery;
    [SerializeField]
    private UnityTransportManager _unityTransportManager;

    private void Start()
    {
        _networkServerDiscovery.Discovery.ServerDiscovered += server => Debug.Log($"Found {server.Address}:{server.Port}");
        _networkServerDiscovery.Discovery.ServerRemoved += (server, serverLossReason) => Debug.Log($"{server.Address} left: {serverLossReason}");
    }

    public async void Join(DiscoveredServer server) => await _unityTransportManager.StartClientAsync(server.Address.ToString(), server.Port);
}
```

- `ServerDiscovered` is raised when a server is found, and `ServerRemoved` when it leaves the list.
- `ServerRemoveReason.AnsweringStopped` means the server stopped normally, `Expired` means it went silent for **Server Timeout Milliseconds**, and `ScanningStopped` means this peer stopped looking.
- Joining stops the search and empties the list, so read `Address` and `Port` before you start the client, as `Join` does.
- Copy what you need from a `DiscoveredServer` instead of keeping it, because it is reused once `ServerRemoved` has been raised.
- Call `Discovery.ScanNow()` to look again at once, for a refresh button.

## Show a name, map or player count

The server sets the details, and every client reads them:

```csharp
[NetworkType]
public struct LobbyDetails
{
    public string Name;
    public byte PlayerCount;
}

// On the server, as often as the details change.
_networkServerDiscovery.Discovery.SetServerDetails(new LobbyDetails { Name = "Harbour", PlayerCount = 3 });

// On a client.
if (server.TryReadDetails(out LobbyDetails lobbyDetails))
    Debug.Log($"{lobbyDetails.Name}: {lobbyDetails.PlayerCount} playing");
```

The details can be any `[NetworkType]` type or a string, up to 1024 bytes. Clients raise `ServerDetailsChanged` when a server's details change.

## Fix an empty server list

- **Use the same Port and Application Key on both sides.** A server with another key is never listed.
- **Allow the game through the firewall.** Windows asks the first time each build opens a network port; a refused prompt blocks discovery.
- **Try another network if the list stays empty.** Some networks, such as guest Wi-Fi and some office networks, block devices from seeing each other. Connect by address instead, as in [Connecting across networks](../../core-api/transports/connecting-across-networks.md).
- **Use a server list or a relay for players over the internet.** Discovery only sees the local network.
- **Expect nothing in a WebGL build.** Browsers cannot use discovery.
