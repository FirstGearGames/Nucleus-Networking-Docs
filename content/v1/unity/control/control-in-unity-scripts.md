---
title: "Control in a Unity script"
---

> **Driving the core API directly?** See [Reading who controls a system](../../core-api/control/controlling-a-system.md).

A `NucleusBehaviour` runs on every peer that has the object, not just the controller. Check control before doing anything only the controller should do.

## Check control with IsController

Inherit `NucleusBehaviour<TComponent0>`, or the non-generic `NucleusBehaviour` when another component, such as a `NetworkTransform`, declares the system and you only need the checks. Then call `IsController(ControllerType)`:

```csharp
public class Health : NucleusBehaviour<HealthComponent>
{
    private void ApplyDamage(int amount)
    {
        if (!IsController(ControllerType.AnyController))
            return;

        Component.Health.Value -= amount;
    }
}
```

| `ControllerType` | True when |
|---|---|
| `Server` | This peer is the server and no client controls the system. |
| `Client` | This peer is the client that controls the system. |
| `AnyController` | This peer is the controller either way. It combines `Server` and `Client`. |

`IsController` returns false while no system is linked, so it is safe to call anytime.

## Choose which system a script uses

Every `NucleusBehaviour` has a **System** setting in the Inspector:

| System | The script uses |
|---|---|
| **Project Default** | The choice your project settings make, which is **First** unless you change it. This is where every script starts. |
| **Self** | A system of its own. On the non-generic `NucleusBehaviour` it is a system with no components, for a script that wants its own control and calls. |
| **First** | The object's first system. A `NucleusBehaviour<TComponent0>` adds its components to that system, so several scripts share one system. |
| **Script** | The system another script on the same object holds, named in the **System Source** field beneath it. |

One shared system costs less than a system for each script, which is why **First** is the default. The script's components are added to the object's first system, such as the one its `NetworkTransform` creates, before that system starts, and `Component` is the component added for this script, even when another script declares the same type. When no other script on the object declares a system, the scripts set to **First** create one between them. A script that overrides `CanStartSystem` to return `false` holds the start of that shared system until you call `NetworkSystemObject.Spawn`.

A script on **Project Default** gets a system of its own instead when it names its own system type, as `NucleusBehaviour<TSystem, TComponent0>` does with a type other than `NetworkSystem`, or when it is added to an object that has already spawned.

To use the components another script already holds instead, set **System** to **Script** and drag that script, such as the turret's `NetworkTransform`, into **System Source**. The chosen system must carry `TComponent0`, or the behaviour links nothing and logs an error.

To choose in code, call `TrySetSystemAttachment(SystemAttachment.Script, script)`, or pass another `SystemAttachment` with no script. Call it on the prefab or before the object is activated: the first system is built from every script's choice as the first script wakes, so a call from your script's own `Awake` can come too late. It returns `false` and logs an error for a script on another object, a destroyed script, and a source that leads back to the behaviour. **First** chosen after the first system has started adds nothing to it. Every peer must make the same choice, because **Self** and **First** change the object's systems.

## Set the project default

**Project Default** means **First** for every script until you change it:

1. Open **Tools > Nucleus** and select the **Setup** tab.
2. Under **Project**, click **Create Project Settings**.
3. Set **Declaring Behaviours** and **Adopting Behaviours** to **Self** or **First**.

The settings are saved in `Assets/Resources/NucleusProjectSettings.asset`, so the server and its clients agree when they run the same build.

## Use the loud guards only for programming errors

`EnsureIsController(ControllerType)` and `EnsureIsStarted(Invoker)` return the same answer as `IsController` and `IsStarted`, but log a warning naming the calling member when it is false, once per calling member on each behaviour.

- Use `IsController` and `IsStarted` where a false answer is normal: input handling, RPC sends and per-frame or per-tick hooks all run on peers that do not control the object.
- Use the `Ensure` forms only where reaching the code without that control or role is a bug, such as a server-only method called only by other server code.

## Check roles with IsStarted, not control

`IsStarted(Invoker)` reports whether this peer's server or client role is running. `Invoker` has only `Server` and `Client`; check a host with `IsHostStarted`.

A role is not control. On a host, `IsStarted(Invoker.Server)` is true for every object, including ones a client controls. Use `IsController` to ask whether this peer controls the object, and `IsStarted` or `IsHostStarted` for setup that depends only on the role.

## React to control changing

Override `OnControllerChanged`. It fires on every peer when control of the linked system moves:

```csharp
protected override void OnControllerChanged(Connection previousControllerConnection, Connection currentControllerConnection)
{
    // previousControllerConnection and currentControllerConnection are null for the server
}
```

It does not fire when a system links, even if this peer is already the controller. Read `IsController` in `OnSystemLinked` for the starting state.

## Read NetworkSystem only while linked

`NetworkSystem` is null before the system links and after it unlinks. It is set when `OnSystemLinked` runs and still readable during `OnSystemUnlinked`. Reading it from `Awake` or an inspector callback reads it before the link.
