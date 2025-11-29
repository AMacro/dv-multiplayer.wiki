## Table of Contents

### MPAPI

- [MultiplayerAPI](#multiplayerapi)

### MPAPI.Interfaces

- [IClient](#iclient)
- [IMultiplayerAPI](#imultiplayerapi)
- [INetIdProvider](#inetidprovider)
- [IPlayer](#iplayer)
- [IServer](#iserver)

### MPAPI.Interfaces.Packets

- [IPacket](#ipacket)
- [ISerializablePacket](#iserializablepacket)

### MPAPI.Types

- [MultiplayerCompatibility](#multiplayercompatibility)
- [TaskNetworkData](#tasknetworkdata)
- [TaskNetworkData&lt;T&gt;](#tasknetworkdatalttgt)

### MPAPI.Util

- [BinaryReaderWriterExtensions](#binaryreaderwriterextensions)

---
<br></br>

<!-- Source: mpapi\interfaces\iclient.md -->

# IClient

Namespace: MPAPI.Interfaces

Interface for interacting with Multiplayer mod client instances.

```csharp
public interface IClient
```

## Properties

### **PlayerId**

Gets Player Id of the local player.

```csharp
public abstract byte PlayerId { get; }
```

#### Property Value

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

**Remarks:**

The local player does not have an [IPlayer](#iplayer) object.

### **Players**

Gets [IPlayer](#iplayer) objects for all players connected to the server.

```csharp
public abstract IReadOnlyCollection<IPlayer> Players { get; }
```

#### Property Value

[IReadOnlyCollection&lt;IPlayer&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1)<br>

### **PlayerCount**

Gets number of players currently connected to the server.

```csharp
public abstract int PlayerCount { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **IsConnected**

Gets connection state for the client.

```csharp
public abstract bool IsConnected { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Ping**

Gets ping for the client.

```csharp
public abstract int Ping { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Methods

### **RegisterReadyBlock(ModInfo)**

Registers a block to prevent the client from sending the 'Ready' signal to the server until all mods have called 'CancelReadyBlock'.

```csharp
void RegisterReadyBlock(ModInfo modInfo)
```

#### Parameters

`modInfo` ModInfo<br>
Mod information.

**Remarks:**

Only required if the mod needs complete loading prior to receiving game state from the server.

### **CancelReadyBlock(ModInfo)**

Cancels a previously registered ready block.

```csharp
void CancelReadyBlock(ModInfo modInfo)
```

#### Parameters

`modInfo` ModInfo<br>
Mod information.

**Remarks:**

All registered blocks must be cancelled prior to the client sending the 'Ready' signal to the server.

### **GetPlayer(Byte)**

Gets the [IPlayer](#iplayer) for player by Id.

```csharp
IPlayer GetPlayer(byte playerId)
```

#### Parameters

`playerId` [Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[IPlayer](#iplayer)<br>
[IPlayer](#iplayer) object if found, otherwise `null`.

### **RegisterPacket&lt;T&gt;(ClientPacketHandler&lt;T&gt;)**

Register a packet type that uses automatic serialisation.

```csharp
void RegisterPacket<T>(ClientPacketHandler<T> handler)
```

#### Type Parameters

`T`<br>
Packet type implementing [IPacket](#ipacket).

#### Parameters

`handler` ClientPacketHandler&lt;T&gt;<br>
Handler to call when packet is received.

### **RegisterSerializablePacket&lt;T&gt;(ClientPacketHandler&lt;T&gt;)**

Register a packet type that uses manual serialisation.

```csharp
void RegisterSerializablePacket<T>(ClientPacketHandler<T> handler)
```

#### Type Parameters

`T`<br>
Packet type implementing [ISerializablePacket](#iserializablepacket).

#### Parameters

`handler` ClientPacketHandler&lt;T&gt;<br>
Handler to call when packet is received.

### **SendPacketToServer&lt;T&gt;(T, Boolean)**

Send a packet based on [IPacket](#ipacket) to the server.

```csharp
void SendPacketToServer<T>(T packet, bool reliable)
```

#### Type Parameters

`T`<br>
Packet type.

#### Parameters

`packet` T<br>
Packet to send.

`reliable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to send reliably.

### **SendSerializablePacketToServer&lt;T&gt;(T, Boolean)**

Send a packet based on [ISerializablePacket](#iserializablepacket) to the server.

```csharp
void SendSerializablePacketToServer<T>(T packet, bool reliable)
```

#### Type Parameters

`T`<br>
Packet type.

#### Parameters

`packet` T<br>
Packet to send.

`reliable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to send reliably.

## Events

### **OnPlayerConnected**

Event fired when a player connects.

```csharp
public abstract event Action<IPlayer> OnPlayerConnected;
```

**Remarks:**

The event handler receives an [IPlayer](#iplayer) object for the connected player.

### **OnPlayerDisconnected**

Event fired when a player disconnects, but before the [IPlayer](#iplayer) object is destroyed.

```csharp
public abstract event Action<IPlayer> OnPlayerDisconnected;
```

**Remarks:**

The event handler receives an [IPlayer](#iplayer) object for the disconnected player.

---
<br></br>

<!-- Source: mpapi\interfaces\imultiplayerapi.md -->

# IMultiplayerAPI

Namespace: MPAPI.Interfaces

Main interface for interacting with the Multiplayer mod.

```csharp
public interface IMultiplayerAPI
```

## Properties

### **SupportedApiVersion**

Gets the version of the Multiplayer API that the Multiplayer mod supports.

```csharp
public abstract string SupportedApiVersion { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **MultiplayerVersion**

Gets the version of the Multiplayer mod itself.

```csharp
public abstract string MultiplayerVersion { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **IsMultiplayerLoaded**

Gets whether the multiplayer mod is currently loaded and active.

```csharp
public abstract bool IsMultiplayerLoaded { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsConnected**

Returns true if either a host or client exist.

```csharp
public abstract bool IsConnected { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsHost**

Gets whether this instance is host.

```csharp
public abstract bool IsHost { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsDedicatedServer**

Gets whether this instance is a dedicated server.

```csharp
public abstract bool IsDedicatedServer { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsSinglePlayer**

Gets whether this current session is single player.

```csharp
public abstract bool IsSinglePlayer { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **TICK_RATE**

The number of ticks per second (currently 24).
 Used to calculate the fixed tick interval: TICK_INTERVAL = 1.0f / TICK_RATE.

```csharp
public abstract uint TICK_RATE { get; }
```

#### Property Value

[UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>

### **CurrentTick**

The current game tick.

```csharp
public abstract uint CurrentTick { get; }
```

#### Property Value

[UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>

## Methods

### **SetModCompatibility(String, MultiplayerCompatibility)**

Sets the mod's compatibility requirements.

```csharp
void SetModCompatibility(string modId, MultiplayerCompatibility compatibility)
```

#### Parameters

`modId` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
String representing the your mod's Id (`ModEntry.Info.Id`).

`compatibility` [MultiplayerCompatibility](#multiplayercompatibility)<br>
ModCompatibility flags representing installation host/client requirements.

### **TryGetNetId&lt;T&gt;(T, UInt16&)**

Gets the NetId for an object.

```csharp
bool TryGetNetId<T>(T obj, UInt16& netId)
```

#### Type Parameters

`T`<br>

#### Parameters

`obj` T<br>
The object you want the NetId for.

`netId` [UInt16&](https://docs.microsoft.com/en-us/dotnet/api/system.uint16&)<br>
When this method returns, contains the NetId associated with the specified object, if found; otherwise, 0.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`True` if a NetId for the object was found; otherwise, `false`.

### **TryGetObjectFromNetId&lt;T&gt;(UInt16, T&)**

Gets the object for a NetId.

```csharp
bool TryGetObjectFromNetId<T>(ushort netId, T& obj)
```

#### Type Parameters

`T`<br>

#### Parameters

`netId` [UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)<br>
The non-zero NetId for the object.

`obj` T&<br>
When this method returns, contains the object associated with the NetId, if found; otherwise `null`.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`True` if the object was found; otherwise, `false`.

### **TryGetNetId&lt;T&gt;(T, UInt32&)**

Gets the NetId for an object.

```csharp
bool TryGetNetId<T>(T obj, UInt32& netId)
```

#### Type Parameters

`T`<br>

#### Parameters

`obj` T<br>
The object you want the NetId for.

`netId` [UInt32&](https://docs.microsoft.com/en-us/dotnet/api/system.uint32&)<br>
When this method returns, contains the NetId associated with the specified object, if found; otherwise, 0.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`True` if a NetId for the object was found; otherwise, `false`.

### **TryGetObjectFromNetId&lt;T&gt;(UInt32, T&)**

Gets the object for a NetId.

```csharp
bool TryGetObjectFromNetId<T>(uint netId, T& obj)
```

#### Type Parameters

`T`<br>

#### Parameters

`netId` [UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>
The non-zero NetId for the object.

`obj` T&<br>
When this method returns, contains the object associated with the NetId, if found; otherwise `null`.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`True` if the object was found; otherwise, `false`.

### **RegisterPaintTheme(PaintTheme)**

Registers a PaintTheme and returns its netId.

```csharp
uint RegisterPaintTheme(PaintTheme theme)
```

#### Parameters

`theme` PaintTheme<br>
The `DV.Customization.Paint.PaintTheme` to be registered.

#### Returns

[UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>
Non-zero, unique Id if the theme was successfully registered, otherwise 0.

**Remarks:**

PaintThemes must be registered each time the client or server starts, registration is not persistent across sessions.

### **UnregisterPaintTheme(PaintTheme)**

Unregisters a PaintTheme.

```csharp
void UnregisterPaintTheme(PaintTheme theme)
```

#### Parameters

`theme` PaintTheme<br>
The `DV.Customization.Paint.PaintTheme` to be unregistered.

**Remarks:**

Base game PaintThemes cannot be unregistered.

### **RegisterTaskType&lt;TCustomTask, TTaskNetworkData&gt;(TaskType)**

Registers a [TaskNetworkData&lt;T&gt;](#tasknetworkdatalttgt) serialiser/deserialiser for a custom `DV.Logic.Job.Task` type for multiplayer synchronisation.

```csharp
bool RegisterTaskType<TCustomTask, TTaskNetworkData>(TaskType taskType)
```

#### Type Parameters

`TCustomTask`<br>
The concrete `DV.Logic.Job.Task` type to register.

`TTaskNetworkData`<br>
The [TaskNetworkData&lt;T&gt;](#tasknetworkdatalttgt) type that handles serialisation and deserialisation for .
 Must have a parameterless constructor and implement [TaskNetworkData&lt;T&gt;.FromTask(Task)](mpapi/types/tasknetworkdata-1#fromtasktask) to convert from the task.

#### Parameters

`taskType` TaskType<br>
The `DV.Logic.Job.TaskType` enum value associated with this task type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the task type was successfully registered; `false` if the task type was already registered or registration failed.

**Remarks:**

This method automatically handles conversion by instantiating , calling its 
 [TaskNetworkData&lt;T&gt;.FromTask(Task)](mpapi/types/tasknetworkdata-1#fromtasktask) method for serialisation, and creating empty instances for deserialisation.

### **UnregisterTaskType&lt;TCustomTask&gt;(TaskType)**

Unregisters a previously registered custom `DV.Logic.Job.Task` type.

```csharp
bool UnregisterTaskType<TCustomTask>(TaskType taskType)
```

#### Type Parameters

`TCustomTask`<br>
The concrete `DV.Logic.Job.Task` type to unregister.

#### Parameters

`taskType` TaskType<br>
The `DV.Logic.Job.TaskType` enum value associated with the task type to unregister.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the task type was successfully unregistered; `false` if the task type was not found or is a base-game task type.

**Remarks:**

This method allows removal of custom or extended task types from the multiplayer system. 
 Base-game task types cannot be unregistered.

### **ConvertTasks(IEnumerable&lt;Task&gt;)**

Converts an IEnumerable collection of `DV.Logic.Job.Task` into an array of [TaskNetworkData](#tasknetworkdata).

```csharp
TaskNetworkData[] ConvertTasks(IEnumerable<Task> tasks)
```

#### Parameters

`tasks` [IEnumerable&lt;Task&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The collection of tasks to convert.

#### Returns

[TaskNetworkData[]](#tasknetworkdata)<br>
An array of [TaskNetworkData](#tasknetworkdata) representing the tasks.

### **ConvertTask(Task)**

Converts a `DV.Logic.Job.Task` into a [TaskNetworkData](#tasknetworkdata).

```csharp
TaskNetworkData ConvertTask(Task task)
```

#### Parameters

`task` Task<br>
The task to convert.

#### Returns

[TaskNetworkData](#tasknetworkdata)<br>
A [TaskNetworkData](#tasknetworkdata) representing the task.

### **ConvertTask(TaskType)**

Retrieves a [TaskNetworkData](#tasknetworkdata) for the specified `DV.Logic.Job.TaskType`.

```csharp
TaskNetworkData ConvertTask(TaskType taskType)
```

#### Parameters

`taskType` TaskType<br>
The task type to convert.

#### Returns

[TaskNetworkData](#tasknetworkdata)<br>
A [TaskNetworkData](#tasknetworkdata) representing the task.

## Events

### **OnTick**

Event fired when a game/network tick occurs.
 Ticks occur at a fixed interval (TICK_INTERVAL = 1/TICK_RATE) and are useful for synchronisation, batching, and processing changes.
 
 The tick parameter can be used to determine if non-reliable packets have been dropped and to sequence actions for rollbacks or preventing stale data from being processed.
 
 Example: In Multiplayer's TrainCar simulation sync, small changes are cached when they occur but sent as a single packet per TrainCar when OnTick fires, reducing network overhead.

```csharp
public abstract event Action<uint> OnTick;
```

**Remarks:**

The event handler receives a [UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32) representing the current tick number.

---
<br></br>

<!-- Source: mpapi\interfaces\inetidprovider.md -->

# INetIdProvider

Namespace: MPAPI.Interfaces

Provides methods for mapping between built-in game objects and their network identifiers in the Multiplayer system.

```csharp
public interface INetIdProvider
```

**Remarks:**

This interface enables bidirectional lookup between game objects and their corresponding network IDs,
 which are used to synchronise object references across the network. Only objects that are actively
 synchronised by Multiplayer mod will have associated network identifiers.
 
 Additional objects from the base-game will be added as Multiplayer features are implemented. If there are
 specific object types you would like to see supported, please create an issue on the Multiplayer Mod GitHub repository.

## Methods

### **TryGetNetId&lt;T&gt;(T, UInt16&)**

Attempts to retrieve the network identifier for the specified object.

```csharp
bool TryGetNetId<T>(T obj, UInt16& netId)
```

#### Type Parameters

`T`<br>
The type of object to get the network ID for. Must be a reference type.

#### Parameters

`obj` T<br>
The object to get the network identifier for.

`netId` [UInt16&](https://docs.microsoft.com/en-us/dotnet/api/system.uint16&)<br>
When this method returns, contains the network identifier associated with the object if found; 
 otherwise, the default value for the type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the network identifier was successfully retrieved; otherwise, `false`.

### **TryGetObject&lt;T&gt;(UInt16, T&)**

Attempts to retrieve the object associated with the specified network identifier.

```csharp
bool TryGetObject<T>(ushort netId, T& obj)
```

#### Type Parameters

`T`<br>
The type of object to retrieve. Must be a reference type.

#### Parameters

`netId` [UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)<br>
The network identifier of the object to retrieve.

`obj` T&<br>
When this method returns, contains the object associated with the network identifier if found; 
 otherwise, the default value for the type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the object was successfully retrieved; otherwise, `false`.

### **TryGetNetId&lt;T&gt;(T, UInt32&)**

Attempts to retrieve the network identifier for the specified object.

```csharp
bool TryGetNetId<T>(T obj, UInt32& netId)
```

#### Type Parameters

`T`<br>
The type of object to get the network ID for. Must be a reference type.

#### Parameters

`obj` T<br>
The object to get the network identifier for.

`netId` [UInt32&](https://docs.microsoft.com/en-us/dotnet/api/system.uint32&)<br>
When this method returns, contains the network identifier associated with the object if found; 
 otherwise, the default value for the type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the network identifier was successfully retrieved; otherwise, `false`.

**Remarks:**

This method is for network identifiers represented as unsigned 32-bit integers, and is typically used where V2 types are involved.

### **TryGetObject&lt;T&gt;(UInt32, T&)**

Attempts to retrieve the object associated with the specified network identifier.

```csharp
bool TryGetObject<T>(uint netId, T& obj)
```

#### Type Parameters

`T`<br>
The type of object to retrieve. Must be a reference type.

#### Parameters

`netId` [UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32)<br>
The network identifier of the object to retrieve.

`obj` T&<br>
When this method returns, contains the object associated with the network identifier if found; 
 otherwise, the default value for the type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the object was successfully retrieved; otherwise, `false`.

**Remarks:**

This method is for network identifiers represented as unsigned 32-bit integers, and is typically used where V2 types are involved.

---
<br></br>

<!-- Source: mpapi\interfaces\iplayer.md -->

# IPlayer

Namespace: MPAPI.Interfaces

Represents a player in the multiplayer session, providing access to player state and information.

```csharp
public interface IPlayer
```

## Properties

### **PlayerId**

Gets the identifier for the player within the session.

```csharp
public abstract byte PlayerId { get; }
```

#### Property Value

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

**Remarks:**

This identifier can be used as a network ID for referencing the player across the network.
 If the player leaves the session the Id will be reassigned to the next player to join.

### **Username**

Gets the username/display name of the player.

```csharp
public abstract string Username { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Position**

Gets the current world position of the player.

```csharp
public abstract Vector3 Position { get; }
```

#### Property Value

Vector3<br>

### **RotationY**

Gets the current Y-axis rotation of the player.

```csharp
public abstract float RotationY { get; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **IsLoaded**

Gets a value indicating whether the player has finished loading the game world.

```csharp
public abstract bool IsLoaded { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the player has completed world loading and is ready to receive game state updates; otherwise, `false`.

### **IsHost**

Gets a value indicating whether this player is the host of the multiplayer session.

```csharp
public abstract bool IsHost { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the player is the session host; otherwise, `false`.

### **Ping**

Gets the current network ping/latency for this player.

```csharp
public abstract int Ping { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The one-way time in milliseconds between the server and this player.

### **IsOnCar**

Gets a value indicating whether this player is on a car.

```csharp
public abstract bool IsOnCar { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the player is on a car; otherwise, `false`.

### **OccupiedCar**

Gets the train car that the player is currently occupying.

```csharp
public abstract TrainCar OccupiedCar { get; }
```

#### Property Value

TrainCar<br>
The `TrainCar` instance the player is on, or `null` if the player is not on any car.

---
<br></br>

<!-- Source: mpapi\interfaces\iserver.md -->

# IServer

Namespace: MPAPI.Interfaces

Interface for interacting with Multiplayer mod server instances.

```csharp
public interface IServer
```

## Properties

### **PlayerCount**

Gets number of players currently connected to the server.

```csharp
public abstract int PlayerCount { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Players**

Gets [IPlayer](#iplayer) objects for all players connected to the server.

```csharp
public abstract IReadOnlyCollection<IPlayer> Players { get; }
```

#### Property Value

[IReadOnlyCollection&lt;IPlayer&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1)<br>

## Methods

### **GetPlayer(Byte)**

Gets [IPlayer](#iplayer) for player by Id.

```csharp
IPlayer GetPlayer(byte id)
```

#### Parameters

`id` [Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
Id for the player.

#### Returns

[IPlayer](#iplayer)<br>
[IPlayer](#iplayer) object if found, otherwise `null`.

### **RegisterPacket&lt;T&gt;(ServerPacketHandler&lt;T&gt;)**

Register a packet type that uses automatic serialisation.

```csharp
void RegisterPacket<T>(ServerPacketHandler<T> handler)
```

#### Type Parameters

`T`<br>
Packet type implementing [IPacket](#ipacket).

#### Parameters

`handler` ServerPacketHandler&lt;T&gt;<br>
Handler to call when packet is received.

### **RegisterSerializablePacket&lt;T&gt;(ServerPacketHandler&lt;T&gt;)**

Register a packet type that uses manual serialisation.

```csharp
void RegisterSerializablePacket<T>(ServerPacketHandler<T> handler)
```

#### Type Parameters

`T`<br>
Packet type implementing [ISerializablePacket](#iserializablepacket).

#### Parameters

`handler` ServerPacketHandler&lt;T&gt;<br>
Handler to call when packet is received.

### **SendPacketToAll&lt;T&gt;(T, Boolean, Boolean, IPlayer)**

Send a packet based on [IPacket](#ipacket) to all connected players.

```csharp
void SendPacketToAll<T>(T packet, bool reliable, bool excludeSelf, IPlayer excludePlayer)
```

#### Type Parameters

`T`<br>
Packet type.

#### Parameters

`packet` T<br>
Packet to send.

`reliable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to send reliably.

`excludeSelf` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Sends the packet to the local client when `false`, skips sending to the local client when `true`.

`excludePlayer` [IPlayer](#iplayer)<br>
[IPlayer](#iplayer) To be excluded from this broadcast.

### **SendSerializablePacketToAll&lt;T&gt;(T, Boolean, Boolean, IPlayer)**

Send a packet based on [ISerializablePacket](#iserializablepacket) to all connected players.

```csharp
void SendSerializablePacketToAll<T>(T packet, bool reliable, bool excludeSelf, IPlayer excludePlayer)
```

#### Type Parameters

`T`<br>
Packet type.

#### Parameters

`packet` T<br>
Packet to send.

`reliable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to send reliably.

`excludeSelf` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Sends the packet to the local client when `false`, skips sending to the local client when `true`.

`excludePlayer` [IPlayer](#iplayer)<br>
[IPlayer](#iplayer) To be excluded from this broadcast.

### **SendPacketToPlayer&lt;T&gt;(T, IPlayer, Boolean)**

Send a packet based on [IPacket](#ipacket) to a specific player.

```csharp
void SendPacketToPlayer<T>(T packet, IPlayer player, bool reliable)
```

#### Type Parameters

`T`<br>
Packet type.

#### Parameters

`packet` T<br>
Packet to send.

`player` [IPlayer](#iplayer)<br>
Target player.

`reliable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to send reliably.

### **SendSerializablePacketToPlayer&lt;T&gt;(T, IPlayer, Boolean)**

Send a packet based on [ISerializablePacket](#iserializablepacket) to a specific player.

```csharp
void SendSerializablePacketToPlayer<T>(T packet, IPlayer player, bool reliable)
```

#### Type Parameters

`T`<br>
Packet type.

#### Parameters

`packet` T<br>
Packet to send.

`player` [IPlayer](#iplayer)<br>
Target player.

`reliable` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether to send reliably.

### **AnyPlayerSqrMag(GameObject)**

Returns the distance (Square Magnitude) of the closest player to a given GameObject.

```csharp
float AnyPlayerSqrMag(GameObject gameObject)
```

#### Parameters

`gameObject` GameObject<br>
GameObject to compare players against.

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
Returns the distance (Square Magnitude) of the closest player, or float.MaxValue if no player is nearby.

### **AnyPlayerSqrMag(Vector3)**

Returns the distance (Square Magnitude) of the closest player to a given point.

```csharp
float AnyPlayerSqrMag(Vector3 anchor)
```

#### Parameters

`anchor` Vector3<br>
Anchor point to compare players against.

#### Returns

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>
Returns the distance (Square Magnitude) of the closest player, or float.MaxValue if no player is nearby.

### **SendServerChatMessage(String, IPlayer)**

Sends a server chat message.

```csharp
void SendServerChatMessage(string message, IPlayer excludePlayer)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Message to be sent.

`excludePlayer` [IPlayer](#iplayer)<br>
Player to exclude. If `null`, message will go to all players.

**Remarks:**

Server chat messages are messsages sent from the server, not from a specific player and will be stylised as such.

### **SendWhisperChatMessage(String, IPlayer)**

Sends a chat message to a specific player.

```csharp
void SendWhisperChatMessage(string message, IPlayer player)
```

#### Parameters

`message` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Message to be sent.

`player` [IPlayer](#iplayer)<br>
Recipient player.

### **RegisterChatCommand(String, String, Func&lt;String&gt;, ChatCommandCallback)**

Registers a chat command e.g. `/server` and optional short command '/s'.

```csharp
bool RegisterChatCommand(string commandLong, string commandShort, Func<string> helpMessage, ChatCommandCallback callback)
```

#### Parameters

`commandLong` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Command to be filtered for, without a leading '/' e.g. 'server'.

`commandShort` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Optional short command to be filtered for, without a leading '/' e.g. 's'.

`helpMessage` [Func&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<br>
Optional callback for a help message e.g. <![CDATA["Send a message as the server (host only)\r\n\t\t/server <message>\r\n\t\t/s <message>"]]>. It is recommended to provide localisation/translation for this string.

`callback` [ChatCommandCallback](mpapi/interfaces/chatcommandcallback)<br>
Action to execute when the command is triggered. First parameter contains message without the command e.g. '/command parameter1 parameter2' will become 'parameter1 parameter2', second parameter is the player who executed the command.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the command was successfully registered, false if registration failed (e.g. command already exists).

### **RegisterChatFilter(ChatFilterDelegate)**

Registers a chat filter that processes non-command messages in registration order.
 Filters form a chain where each filter can either allow the message to continue to the next filter or block further processing.
 If all filters return `true`, the message will be sent to all players (default action).
 This filter also applies to whispered messages, regardless of source (player or server).

```csharp
void RegisterChatFilter(ChatFilterDelegate callback)
```

#### Parameters

`callback` [ChatFilterDelegate](mpapi/interfaces/chatfilterdelegate)<br>
Filter function type `ChatFilterDelegate` that processes the message. First delegate parameter is the message content, second parameter is the player who sent the message. Return `true` to pass the message to the next filter/default action, `false` to block propagation.

## Events

### **OnPlayerConnected**

Event fired when a player connects and is authenticated, but before the player receives game state information.

```csharp
public abstract event Action<IPlayer> OnPlayerConnected;
```

**Remarks:**

The event handler receives an [IPlayer](#iplayer) object for the connected player. This event is not triggered for the local-client player on the host.

### **OnPlayerDisconnected**

Event fired when a player disconnects, but before the [IPlayer](#iplayer) object is destroyed.

```csharp
public abstract event Action<IPlayer> OnPlayerDisconnected;
```

**Remarks:**

The event handler receives an [IPlayer](#iplayer) object for the connected player.

### **OnPlayerReady**

Event fired when a player has signalled they are ready for game state information.

```csharp
public abstract event Action<IPlayer> OnPlayerReady;
```

**Remarks:**

This event occurs after the server has sent the game state, it does not guarantee the player has finished generating all cars, jobs, etc.

---
<br></br>

<!-- Source: mpapi\interfaces\packets\ipacket.md -->

# IPacket

Namespace: MPAPI.Interfaces.Packets

Base interface for packets using automatic serialisation.

```csharp
public interface IPacket
```

---
<br></br>

<!-- Source: mpapi\interfaces\packets\iserializablepacket.md -->

# ISerializablePacket

Namespace: MPAPI.Interfaces.Packets

Base interface for packets using manual serialisation.
 Implementing classes must handle their own serialisation/deserialisation.

```csharp
public interface ISerializablePacket
```

## Methods

### **Serialize(BinaryWriter)**

Serialise the packet data to the provided [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter).

```csharp
void Serialize(BinaryWriter writer)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
[BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to serialise data to.

### **Deserialize(BinaryReader)**

Deserialise the packet data from the provided [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader).

```csharp
void Deserialize(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
[BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to deserialise data from.

---
<br></br>

<!-- Source: mpapi\multiplayerapi.md -->

# MultiplayerAPI

Namespace: MPAPI

Provides an API interface for accessing Multiplayer Mod functionality and managing server/client instances.

```csharp
public static class MultiplayerAPI
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [MultiplayerAPI](#multiplayerapi)

**Remarks:**

This class serves as the main entry point for the Multiplayer API, providing events for server and client lifecycle management,
 and access to the current server, client, and API instances.

## Properties

### **LoadedApiVersion**

Gets the version of the Multiplayer API DLL that is currently loaded.

```csharp
public static string LoadedApiVersion { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The version string of the API DLL.

### **SupportedApiVersion**

Gets the version of the Multiplayer API that the Multiplayer mod supports.

```csharp
public static string SupportedApiVersion { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The supported API version string, or `null` if multiplayer is not loaded.

**Remarks:**

This indicates the API version that the Multiplayer mod was built against and is compatible with.
 If this differs from [MultiplayerAPI.LoadedApiVersion](mpapi/multiplayerapi#loadedapiversion), there may be compatibility issues.

### **MultiplayerVersion**

Gets the version of the Multiplayer mod itself.

```csharp
public static string MultiplayerVersion { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Multiplayer mod version string, or `null` if multiplayer is not loaded.

### **IsMultiplayerLoaded**

Gets whether the Multiplayer mod is available.

```csharp
public static bool IsMultiplayerLoaded { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Instance**

Gets the current API instance (`null` if Multiplayer mod is not loaded).

```csharp
public static IMultiplayerAPI Instance { get; }
```

#### Property Value

[IMultiplayerAPI](#imultiplayerapi)<br>

### **Server**

Gets the current Server API instance (`null` if Multiplayer mod is not loaded or server not running).

```csharp
public static IServer Server { get; }
```

#### Property Value

[IServer](#iserver)<br>

### **Client**

Gets the current Client API instance (`null` if Multiplayer mod is not loaded or client not running).

```csharp
public static IClient Client { get; }
```

#### Property Value

[IClient](#iclient)<br>

## Events

### **ServerStarted**

Event fired when a server instance has been created.

```csharp
public static event Action<IServer> ServerStarted;
```

**Remarks:**

This event provides access to the [IServer](#iserver) instance that was started.

### **ClientStarted**

Event fired when a client instance has been created.

```csharp
public static event Action<IClient> ClientStarted;
```

**Remarks:**

This event provides access to the [IClient](#iclient) instance that was started.

### **ServerStopped**

Event fired when a server instance is stopped.

```csharp
public static event Action ServerStopped;
```

### **ClientStopped**

Event fired when a client instance is stopped.

```csharp
public static event Action ClientStopped;
```

---
<br></br>

<!-- Source: mpapi\types\multiplayercompatibility.md -->

# MultiplayerCompatibility

Namespace: MPAPI.Types

Defines how a mod works with multiplayer functionality.

```csharp
public enum MultiplayerCompatibility
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → [MultiplayerCompatibility](#multiplayercompatibility)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable), [ISpanFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.ispanformattable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.iformattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/system.iconvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| Undefined | 0 | Mod has not defined compatibility. If the host is using this mod all clients must also have it. If a client is using this mod and the host is not, the client will be unable to join the game. |
| Incompatible | 1 | Mod is incompatible with multiplayer. The mod must be disabled if Multiplayer Mod is enabled. |
| All | 2 | Mod must be installed on the host and all clients. Players without this mod will be unable to join the game. Mods are responsible for disabling behaviour when connecting to a host without the mod. |
| Host | 3 | Mod must be installed on the host. Mods are responsible for disabling their behaviour if the player is not the host. |
| Client | 4 | Mod has no effect on the game play and can be ignored. This should be used for client-only mods e.g. GUI enhancements, controller mods, RUE, etc. |

---
<br></br>

<!-- Source: mpapi\types\tasknetworkdata.md -->

# TaskNetworkData

Namespace: MPAPI.Types

Base class for serialising and deserialising job task data for transmission by Multiplayer mod.
 Not intended for direct use; inherit via [TaskNetworkData&lt;T&gt;](#tasknetworkdatalttgt).

```csharp
public abstract class TaskNetworkData
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [TaskNetworkData](#tasknetworkdata)

## Properties

### **TaskNetId**

Gets or sets the unique network identifier for this task within its job.

```csharp
public ushort TaskNetId { get; set; }
```

#### Property Value

[UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)<br>

### **State**

Gets or sets the current state of the task.
 See `DV.Logic.Job.TaskState` for possible values.

```csharp
public TaskState State { get; set; }
```

#### Property Value

TaskState<br>

### **TaskStartTime**

Gets or sets the time at which the task started, in seconds since the job began.

```csharp
public float TaskStartTime { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **TaskFinishTime**

Gets or sets the time at which the task finished, in seconds since the job began.

```csharp
public float TaskFinishTime { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **IsLastTask**

Gets or sets a value indicating whether this is the last task in the job sequence.

```csharp
public bool IsLastTask { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **TimeLimit**

Gets or sets the time limit for completing the task, in seconds.

```csharp
public float TimeLimit { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **TaskType**

Gets or sets the type of the task.
 See `DV.Logic.Job.TaskType` for possible values.

```csharp
public TaskType TaskType { get; set; }
```

#### Property Value

TaskType<br>

## Constructors

### **TaskNetworkData()**

```csharp
protected TaskNetworkData()
```

## Methods

### **Serialize(BinaryWriter)**

Serialises the task network data to the specified [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter).
 Implementations should write all relevant fields for network transmission.

```csharp
public abstract void Serialize(BinaryWriter writer)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
The [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to write data to.

**Remarks:**

The first line of the implementation should call `MPAPI.Types.TaskNetworkData`1.SerializeCommon(System.IO.BinaryWriter)`.

### **Deserialize(BinaryReader)**

Deserialises the task network data from the specified [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader).
 Implementations should read all relevant fields in the same order and size as written by [TaskNetworkData.Serialize(BinaryWriter)](mpapi/types/tasknetworkdata#serializebinarywriter).

```csharp
public abstract void Deserialize(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
The [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to read data from.

**Remarks:**

The first line of the implementation should call `MPAPI.Types.TaskNetworkData`1.DeserializeCommon(System.IO.BinaryReader)`.

### **ToTask(Dictionary`2&)**

Converts this [TaskNetworkData](#tasknetworkdata) instance into a `DV.Logic.Job.Task` object
 compatible with the job/task system, and adds them to the provided dictionary.

```csharp
public abstract Task ToTask(Dictionary`2& netIdToTask)
```

#### Parameters

`netIdToTask` [Dictionary`2&](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2&)<br>
A reference to a [Dictionary&lt;TKey, TValue&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2) that will be populated with deserialized `DV.Logic.Job.Task` instances.
 Each key is a netTaskId (`ushort`), and each value is the corresponding `DV.Logic.Job.Task` object.

#### Returns

Task<br>
A `DV.Logic.Job.Task` instance representing the deserialized data.

**Remarks:**

Implementations should add all relevant `DV.Logic.Job.Task` instances to `netIdToTask`.
 This allows aggregation of multiple tasks from different [TaskNetworkData](#tasknetworkdata) objects into a single dictionary.

### **GetCars()**

Gets a list of car IDs ([UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)) associated with this task.

```csharp
public abstract List<ushort> GetCars()
```

#### Returns

[List&lt;UInt16&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>
A list of car IDs relevant to the task.

---
<br></br>

<!-- Source: mpapi\types\tasknetworkdata-1.md -->

# TaskNetworkData&lt;T&gt;

Namespace: MPAPI.Types

Generic abstract base class providing type-safe conversion for serialising and deserialising job task data.
 Inherit from this class to implement serialisers for custom `DV.Logic.Job.Task` types.

```csharp
public abstract class TaskNetworkData<T> : TaskNetworkData
```

#### Type Parameters

`T`<br>
The concrete type that inherits from this class.

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [TaskNetworkData](#tasknetworkdata) → [TaskNetworkData&lt;T&gt;](#tasknetworkdatalttgt)

## Properties

### **TaskNetId**

Gets or sets the unique network identifier for this task within its job.

```csharp
public ushort TaskNetId { get; set; }
```

#### Property Value

[UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)<br>

### **State**

Gets or sets the current state of the task.
 See `DV.Logic.Job.TaskState` for possible values.

```csharp
public TaskState State { get; set; }
```

#### Property Value

TaskState<br>

### **TaskStartTime**

Gets or sets the time at which the task started, in seconds since the job began.

```csharp
public float TaskStartTime { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **TaskFinishTime**

Gets or sets the time at which the task finished, in seconds since the job began.

```csharp
public float TaskFinishTime { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **IsLastTask**

Gets or sets a value indicating whether this is the last task in the job sequence.

```csharp
public bool IsLastTask { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **TimeLimit**

Gets or sets the time limit for completing the task, in seconds.

```csharp
public float TimeLimit { get; set; }
```

#### Property Value

[Single](https://docs.microsoft.com/en-us/dotnet/api/system.single)<br>

### **TaskType**

Gets or sets the type of the task.
 See `DV.Logic.Job.TaskType` for possible values.

```csharp
public TaskType TaskType { get; set; }
```

#### Property Value

TaskType<br>

## Constructors

### **TaskNetworkData()**

```csharp
protected TaskNetworkData()
```

## Methods

### **FromTask(Task)**

Populates this [TaskNetworkData](#tasknetworkdata) instance from the specified `DV.Logic.Job.Task` object.

```csharp
public abstract T FromTask(Task task)
```

#### Parameters

`task` Task<br>
The `DV.Logic.Job.Task` to extract data from.

#### Returns

T<br>
This instance, populated with data from the provided task.

**Remarks:**

This method is called by Multiplayer mod when serialising a job.

### **FromTaskCommon(Task)**

Extracts and populates the common task data fields from the specified `DV.Logic.Job.Task` object.
 Should be called as the first step in the `FromTask` implementation of derived classes.

```csharp
protected void FromTaskCommon(Task task)
```

#### Parameters

`task` Task<br>
The `DV.Logic.Job.Task` to extract data from.

### **ToTaskCommon(Task)**

Populates common task data fields to the specified `DV.Logic.Job.Task` object.
 Should be called after the new task has been instantiated `ToTask` implementation of derived classes.

```csharp
protected void ToTaskCommon(Task task)
```

#### Parameters

`task` Task<br>
The `DV.Logic.Job.Task` to populate.

### **SerializeCommon(BinaryWriter)**

Serialises the common task data fields to the specified [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter).
 Should be called as the first step in the `Serialize` implementation of derived classes.

```csharp
protected void SerializeCommon(BinaryWriter writer)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
The [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to write data to.

### **DeserializeCommon(BinaryReader)**

Deserialises the common task data fields from the specified [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader).
 Should be called as the first step in the `Deserialize` implementation of derived classes.

```csharp
protected void DeserializeCommon(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
The [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to read data from.

---
<br></br>

<!-- Source: mpapi\util\binaryreaderwriterextensions.md -->

# BinaryReaderWriterExtensions

Namespace: MPAPI.Util

Provides extension methods for [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) and [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to handle arrays and Unity types.

```csharp
public static class BinaryReaderWriterExtensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [BinaryReaderWriterExtensions](#binaryreaderwriterextensions)<br>
Attributes [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **WriteUShortArray(BinaryWriter, UInt16[])**

Serialises a [UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16) array.

```csharp
public static void WriteUShortArray(BinaryWriter writer, UInt16[] array)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
The [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to write to.

`array` [UInt16[]](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)<br>
The [UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16) array to write. If null, writes 0 as the length.

### **WriteInt32Array(BinaryWriter, Int32[])**

Serialises an [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) array.

```csharp
public static void WriteInt32Array(BinaryWriter writer, Int32[] array)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
The [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to write to.

`array` [Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) array to serialise. If null, serialises 0 as the length.

### **WriteVector3(BinaryWriter, Vector3)**

Serialises a `UnityEngine.Vector3`.

```csharp
public static void WriteVector3(BinaryWriter writer, Vector3 vector)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
The [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to write to.

`vector` Vector3<br>
The `UnityEngine.Vector3` to serialise.

### **WriteQuaternion(BinaryWriter, Quaternion)**

Serialises a `UnityEngine.Quaternion`.

```csharp
public static void WriteQuaternion(BinaryWriter writer, Quaternion quaternion)
```

#### Parameters

`writer` [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter)<br>
The [BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) to write to.

`quaternion` Quaternion<br>
The `UnityEngine.Quaternion` to serialise.

### **ReadUShortArray(BinaryReader)**

Deserialises a [UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16) array.

```csharp
public static UInt16[] ReadUShortArray(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
The [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to deserialise from.

#### Returns

[UInt16[]](https://docs.microsoft.com/en-us/dotnet/api/system.uint16)<br>
The deserialised [UInt16](https://docs.microsoft.com/en-us/dotnet/api/system.uint16) array.

### **ReadInt32Array(BinaryReader)**

Deserialises an [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) array.

```csharp
public static Int32[] ReadInt32Array(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
The [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to deserialise from.

#### Returns

[Int32[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The deserialised [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32) array.

### **ReadVector3(BinaryReader)**

Deserialises a `UnityEngine.Vector3`.

```csharp
public static Vector3 ReadVector3(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
The [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to deserialise from.

#### Returns

Vector3<br>
The deserialised `UnityEngine.Vector3`.

### **ReadQuaternion(BinaryReader)**

Deserialises a `UnityEngine.Quaternion`.

```csharp
public static Quaternion ReadQuaternion(BinaryReader reader)
```

#### Parameters

`reader` [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader)<br>
The [BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to deserialise from.

#### Returns

Quaternion<br>
The deserialised `UnityEngine.Quaternion`.

---
<br></br>
