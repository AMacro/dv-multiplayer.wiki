# MultiplayerAPI.dll v0.1.0.0 API documentation

# All types

|   |   |   |
|---|---|---|
| [MultiplayerAPI Class](#multiplayerapi-class) | [ChatCommandCallback Delegate Class](#chatcommandcallback-delegate-class) | [ChatFilterDelegate Class](#chatfilterdelegate-class) |
| [IClient Interface](#iclient-interface) | [IMultiplayerAPI Interface](#imultiplayerapi-interface) | [INetIdProvider Interface](#inetidprovider-interface) |
| [IPlayer Interface](#iplayer-interface) | [IServer Interface](#iserver-interface) | [IPacket Interface](#ipacket-interface) |
| [ISerializablePacket Interface](#iserializablepacket-interface) | [ClientPacketHandler<T> Class](#clientpackethandlert-class) | [MultiplayerCompatibility Enum](#multiplayercompatibility-enum) |
| [ServerPacketHandler<T> Class](#serverpackethandlert-class) | [TaskNetworkData Class](#tasknetworkdata-class) | [TaskNetworkData<T> Class](#tasknetworkdatat-class) |
| [BinaryReaderWriterExtensions Class](#binaryreaderwriterextensions-class) | [IgnoresAccessChecksToAttribute Class](#ignoresaccesscheckstoattribute-class) |   |
<br></br>

# MultiplayerAPI Class

Namespace: MPAPI

Provides an API interface for accessing Multiplayer Mod functionality and managing server/client instances.

## Remarks

This class serves as the main entry point for the Multiplayer API, providing events for server and client lifecycle management,
and access to the current server, client, and API instances.

## Properties

| Name | Type | Summary |
|---|---|---|
| **LoadedApiVersion** | string | Gets the version of the Multiplayer API DLL that is currently loaded. |
| **SupportedApiVersion** | string | Gets the version of the Multiplayer API that the Multiplayer mod supports. |
| **MultiplayerVersion** | string | Gets the version of the Multiplayer mod itself. |
| **IsMultiplayerLoaded** | bool | Gets whether the Multiplayer mod is available. |
| **Instance** | [IMultiplayerAPI](#imultiplayerapi-interface) | Gets the current API instance (null if Multiplayer mod is not loaded). |
| **Server** | [IServer](#iserver-interface) | Gets the current Server API instance (null if Multiplayer mod is not loaded or server not running). |
| **Client** | [IClient](#iclient-interface) | Gets the current Client API instance (null if Multiplayer mod is not loaded or client not running). |
<br></br>

# ChatCommandCallback Delegate Class

Namespace: MPAPI.Interfaces

Base class: [MulticastDelegate](https://docs.microsoft.com/en-us/dotnet/api/system.multicastdelegate)

Represents the method that will handle chat command execution

## Properties

| Name | Type | Summary |
|---|---|---|
| **Target** | [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) |  |
| **Method** | [MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo) |  |
## Constructors

| Name | Summary |
|---|---|
| **ChatCommandCallback([Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object, IntPtr method)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **BeginInvoke(string message, [IPlayer](#iplayer-interface) sender, [AsyncCallback](https://docs.microsoft.com/en-us/dotnet/api/system.asynccallback) callback, [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object)** | [IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) |  |
| **EndInvoke([IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) result)** | void |  |
| **Invoke(string message, [IPlayer](#iplayer-interface) sender)** | void |  |
<br></br>

# ChatFilterDelegate Class

Namespace: MPAPI.Interfaces

Base class: [MulticastDelegate](https://docs.microsoft.com/en-us/dotnet/api/system.multicastdelegate)

Represents the method that will handle chat message filtering

## Properties

| Name | Type | Summary |
|---|---|---|
| **Target** | [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) |  |
| **Method** | [MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo) |  |
## Constructors

| Name | Summary |
|---|---|
| **ChatFilterDelegate([Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object, IntPtr method)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **BeginInvoke(ref string message, [IPlayer](#iplayer-interface) sender, [AsyncCallback](https://docs.microsoft.com/en-us/dotnet/api/system.asynccallback) callback, [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object)** | [IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) |  |
| **EndInvoke(ref string message, [IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) result)** | bool |  |
| **Invoke(ref string message, [IPlayer](#iplayer-interface) sender)** | bool |  |
<br></br>

# IClient Interface

Namespace: MPAPI.Interfaces

Interface for interacting with Multiplayer mod client instances

## Properties

| Name | Type | Summary |
|---|---|---|
| **PlayerId** | byte | Gets Player Id of the local player |
| **Players** | [IReadOnlyCollection](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1)<[IPlayer](#iplayer-interface)> | Gets IPlayer objects for all players connected to the server |
| **PlayerCount** | int | Gets number of players currently connected to the server |
| **IsConnected** | bool | Gets connection state for the client |
| **Ping** | int | Gets ping for the client |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **CancelReadyBlock(ModInfo modInfo)** | void | Cancels a previously registered ready block |
| **GetPlayer(byte playerId)** | [IPlayer](#iplayer-interface) | Gets IPlayer for player by Id |
| **RegisterPacket([ClientPacketHandler](#clientpackethandlert-class)<T> handler)** | void | Register a packet type that uses automatic serialization |
| **RegisterReadyBlock(ModInfo modInfo)** | void |  |
| **RegisterSerializablePacket([ClientPacketHandler](#clientpackethandlert-class)<T> handler)** | void | Register a packet type that uses manual serialization |
| **SendPacketToServer(T packet, bool reliable)** | void | Send a packet to the server |
| **SendSerializablePacketToServer(T packet, bool reliable)** | void | Send a packet to all connected players |
<br></br>

# IMultiplayerAPI Interface

Namespace: MPAPI.Interfaces

Main interface for interacting with the Multiplayer mod.

## Properties

| Name | Type | Summary |
|---|---|---|
| **SupportedApiVersion** | string | Gets the version of the Multiplayer API that the Multiplayer mod supports. |
| **MultiplayerVersion** | string | Gets the version of the Multiplayer mod itself. |
| **IsMultiplayerLoaded** | bool | Gets whether the multiplayer mod is currently loaded and active |
| **IsConnected** | bool | Returns true if either a host or client exist |
| **IsHost** | bool | Gets whether this instance is host |
| **IsDedicatedServer** | bool | Gets whether this instance is a dedicated server |
| **IsSinglePlayer** | bool | Gets whether this current session is single player |
| **TICK_RATE** | uint | The number of ticks per second (currently 24).<br>Used to calculate the fixed tick interval: TICK_INTERVAL = 1.0f / TICK_RATE. |
| **CurrentTick** | uint | The current game tick. |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **RegisterPaintTheme(string assetName)** | uint | Registers a PaintTheme and returns its ID |
| **RegisterTaskType(TaskType taskType, [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<TGameTask, [TaskNetworkData](#tasknetworkdata-class)> converter, [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<TaskType, [TaskNetworkData](#tasknetworkdata-class)> emptyCreator)** | bool | Registers a serialiser and deserialiser for a custom **DV.Logic.Job.Task** type for multiplayer synchronization. |
| **SetModCompatibility(string modId, [MultiplayerCompatibility](#multiplayercompatibility-enum) compatibility)** | void | Sets the mod's compatibility requirements |
| **TryGetNetId(T obj, out ushort netId)** | bool | Gets the NetId for an object |
| **TryGetObjectFromNetId(ushort netId, out T obj)** | bool | Gets the object for a NetId |
| **UnregisterPaintTheme(uint themeId)** | void | Unregisters a PaintTheme |
| **UnregisterTaskType(TaskType taskType)** | bool | Unregisters a previously registered custom **DV.Logic.Job.Task** type. |
<br></br>

# INetIdProvider Interface

Namespace: MPAPI.Interfaces

Provides methods for mapping between built-in game objects and their network identifiers in the Multiplayer system.

## Remarks

This interface enables bidirectional lookup between game objects and their corresponding network IDs,
which are used to synchronise object references across the network. Only objects that are actively
synchronised by Multiplayer mod will have associated network identifiers.

Additional objects from the base game will be added as Multiplayer features are implemented. If there are
specific object types you would like to see supported, please create an issue on the Multiplayer Mod GitHub repository.

## Methods

| Name | Returns | Summary |
|---|---|---|
| **TryGetNetId(T obj, out ushort netId)** | bool | Attempts to retrieve the network identifier for the specified object. |
| **TryGetObject(ushort netId, out T obj)** | bool | Attempts to retrieve the object associated with the specified network identifier. |
<br></br>

# IPlayer Interface

Namespace: MPAPI.Interfaces

Represents a player in the multiplayer session, providing access to player state and information.

## Properties

| Name | Type | Summary |
|---|---|---|
| **PlayerId** | byte | Gets the identifier for the player within the session. |
| **Username** | string | Gets the username/display name of the player. |
| **Position** | Vector3 | Gets the current world position of the player. |
| **RotationY** | float | Gets the current Y-axis rotation of the player. |
| **IsLoaded** | bool | Gets a value indicating whether the player has finished loading the game world. |
| **IsHost** | bool | Gets a value indicating whether this player is the host of the multiplayer session. |
| **Ping** | int | Gets the current network ping/latency for this player. |
| **IsOnCar** | bool | Gets a value indicating whether this player is on a car. |
| **OccupiedCar** | TrainCar | Gets the train car that the player is currently occupying. |
<br></br>

# IServer Interface

Namespace: MPAPI.Interfaces

Interface for interacting with Multiplayer mod server instances

## Properties

| Name | Type | Summary |
|---|---|---|
| **PlayerCount** | int | Gets number of players currently connected to the server |
| **Players** | [IReadOnlyCollection](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1)<[IPlayer](#iplayer-interface)> | Gets IPlayer objects for all players connected to the server |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **AnyPlayerSqrMag(GameObject gameObject)** | float | Returns the distance (Square Magnitude) of the closest player to a given GameObject |
| **AnyPlayerSqrMag(Vector3 anchor)** | float | Returns the distance (Square Magnitude) of the closest player to a given point |
| **GetPlayer(byte id)** | [IPlayer](#iplayer-interface) | Gets IPlayer for player by Id |
| **RegisterChatCommand(string commandLong, string commandShort, [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-1)<string> helpMessage, [ChatCommandCallback](#chatcommandcallback-delegate-class) callback)** | bool | Registers a chat command e.g. `/server` and optional short command '/s' |
| **RegisterChatFilter([ChatFilterDelegate](#chatfilterdelegate-class) callback)** | void | Registers a chat filter that processes non-command messages in registration order.<br>Filters form a chain where each can either allow the message to continue to the next filter or block further processing.<br>If all filters return true, the message will be sent to all players (default action).<br>This filter also applies to whispered messages, regardless of source (player or server) |
| **RegisterPacket([ServerPacketHandler](#serverpackethandlert-class)<T> handler)** | void | Register a packet type that uses automatic serialization |
| **RegisterSerializablePacket([ServerPacketHandler](#serverpackethandlert-class)<T> handler)** | void | Register a packet type that uses manual serialization |
| **SendPacketToAll(T packet, bool reliable, bool excludeSelf, [IPlayer](#iplayer-interface) excludePlayer)** | void | Send a packet to all connected players |
| **SendPacketToPlayer(T packet, [IPlayer](#iplayer-interface) player, bool reliable)** | void | Send a packet to a specific player |
| **SendSerializablePacketToAll(T packet, bool reliable, bool excludeSelf, [IPlayer](#iplayer-interface) excludePlayer)** | void | Send a packet to all connected players |
| **SendSerializablePacketToPlayer(T packet, [IPlayer](#iplayer-interface) player, bool reliable)** | void | Send a packet to a specific player |
| **SendServerChatMessage(string message, [IPlayer](#iplayer-interface) excludePlayer)** | void | Sends a server chat message |
| **SendWhisperChatMessage(string message, [IPlayer](#iplayer-interface) player)** | void | Sends a chat message to a specific player |
<br></br>

# IPacket Interface

Namespace: MPAPI.Interfaces.Packets

Base interface for packets using automatic serialization

<br></br>

# ISerializablePacket Interface

Namespace: MPAPI.Interfaces.Packets

Base interface for packets using manual serialization
Implementing classes must handle their own serialization/deserialization.

## Methods

| Name | Returns | Summary |
|---|---|---|
| **Deserialize([BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) reader)** | void | Deserialize the packet data from the provided reader |
| **Serialize([BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) writer)** | void | Serialize the packet data to the provided writer |
<br></br>

# ClientPacketHandler\<T\> Class

Namespace: MPAPI.Types

Base class: [MulticastDelegate](https://docs.microsoft.com/en-us/dotnet/api/system.multicastdelegate)

Delegate for handling received packets on the client.

## Properties

| Name | Type | Summary |
|---|---|---|
| **Target** | [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) |  |
| **Method** | [MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo) |  |
## Constructors

| Name | Summary |
|---|---|
| **ClientPacketHandler<T>([Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object, IntPtr method)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **BeginInvoke(T packet, [AsyncCallback](https://docs.microsoft.com/en-us/dotnet/api/system.asynccallback) callback, [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object)** | [IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) |  |
| **EndInvoke([IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) result)** | void |  |
| **Invoke(T packet)** | void |  |
<br></br>

# MultiplayerCompatibility Enum

Namespace: MPAPI.Types

Defines how a mod works with multiplayer functionality.

## Values

| Name | Summary |
|---|---|
| **Undefined** | Mod has not defined compatibility.<br>    If the host is using this mod all clients must also have it.<br>    If a client is using this mod and the host is not, the client will be unable to join the game. |
| **Incompatible** | Mod is incompatible with multiplayer.<br>    The mod must be disabled if Multiplayer Mod is enabled. |
| **All** | Mod must be installed on the host and all clients.<br>    Players without this mod will be unable to join the game.<br>    Mods are responsible for disabling behaviour when connecting to a host without the mod. |
| **Host** | Mod must be installed on the host.<br>    Mods are responsible for disabling their behaviour if the player is not the host. |
| **Client** | Mod has no effect on the game play and can be ignored.<br>    This should be used for client-only mods e.g. GUI enhancements, controller mods, RUE, etc. |
<br></br>

# ServerPacketHandler\<T\> Class

Namespace: MPAPI.Types

Base class: [MulticastDelegate](https://docs.microsoft.com/en-us/dotnet/api/system.multicastdelegate)

Delegate for handling received packets on the server

## Properties

| Name | Type | Summary |
|---|---|---|
| **Target** | [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) |  |
| **Method** | [MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo) |  |
## Constructors

| Name | Summary |
|---|---|
| **ServerPacketHandler<T>([Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object, IntPtr method)** |  |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **BeginInvoke(T packet, [IPlayer](#iplayer-interface) sender, [AsyncCallback](https://docs.microsoft.com/en-us/dotnet/api/system.asynccallback) callback, [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) object)** | [IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) |  |
| **EndInvoke([IAsyncResult](https://docs.microsoft.com/en-us/dotnet/api/system.iasyncresult) result)** | void |  |
| **Invoke(T packet, [IPlayer](#iplayer-interface) sender)** | void |  |
<br></br>

# TaskNetworkData Class

Namespace: MPAPI.Types

Base class for serialising and deserialising job task data for transmission by Multiplayer mod.
Not intended for direct use; inherit via **MPAPI.Types.TaskNetworkData`1**.

## Properties

| Name | Type | Summary |
|---|---|---|
| **TaskNetId** | ushort | Gets or sets the unique network identifier for this task within its job. |
| **State** | TaskState | Gets or sets the current state of the task.<br>See **DV.Logic.Job.TaskState** for possible values. |
| **TaskStartTime** | float | Gets or sets the time at which the task started, in seconds since the job began. |
| **TaskFinishTime** | float | Gets or sets the time at which the task finished, in seconds since the job began. |
| **IsLastTask** | bool | Gets or sets a value indicating whether this is the last task in the job sequence. |
| **TimeLimit** | float | Gets or sets the time limit for completing the task, in seconds. |
| **TaskType** | TaskType | Gets or sets the type of the task.<br>See **DV.Logic.Job.TaskType** for possible values. |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **Deserialize([BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) reader)** | void | Deserializes the task network data from the specified **System.IO.BinaryReader**.<br>Implementations should read all relevant fields in the same order and size as written by **MPAPI.Types.TaskNetworkData.Serialize(System.IO.BinaryWriter)**. |
| **GetCars()** | [List](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<ushort> | Gets a list of car IDs (**System.UInt16**) associated with this task. |
| **Serialize([BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) writer)** | void | Serializes the task network data to the specified **System.IO.BinaryWriter**.<br>Implementations should write all relevant fields for network transmission. |
| **ToTask(ref [Dictionary](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<ushort, Task> netIdToTask)** | Task | Converts this **MPAPI.Types.TaskNetworkData** instance into a **DV.Logic.Job.Task** object<br>compatible with the job/task system, and adds them to the provided dictionary. |
<br></br>

# TaskNetworkData\<T\> Class

Namespace: MPAPI.Types

Base class: [TaskNetworkData](#tasknetworkdata-class)

Generic abstract base class providing type-safe conversion for serialising and deserialising job task data.
Inherit from this class to implement serialisers for custom **DV.Logic.Job.Task** types.

## Properties

| Name | Type | Summary |
|---|---|---|
| **TaskNetId** | ushort | Gets or sets the unique network identifier for this task within its job. |
| **State** | TaskState | Gets or sets the current state of the task.<br>See **DV.Logic.Job.TaskState** for possible values. |
| **TaskStartTime** | float | Gets or sets the time at which the task started, in seconds since the job began. |
| **TaskFinishTime** | float | Gets or sets the time at which the task finished, in seconds since the job began. |
| **IsLastTask** | bool | Gets or sets a value indicating whether this is the last task in the job sequence. |
| **TimeLimit** | float | Gets or sets the time limit for completing the task, in seconds. |
| **TaskType** | TaskType | Gets or sets the type of the task.<br>See **DV.Logic.Job.TaskType** for possible values. |
## Methods

| Name | Returns | Summary |
|---|---|---|
| **FromTask(Task task)** | T | Populates this **MPAPI.Types.TaskNetworkData** instance from the specified **DV.Logic.Job.Task** object. |
<br></br>

# BinaryReaderWriterExtensions Class

Namespace: MPAPI.Util

Provides extension methods for [System.IO.BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) and [System.IO.BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) to handle arrays and Unity types.

## Methods

| Name | Returns | Summary |
|---|---|---|
| **ReadInt32Array([BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) reader)** | [int[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32) | Deserialises an **System.Int32** array. |
| **ReadQuaternion([BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) reader)** | [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html) | Deserialises a **UnityEngine.Quaternion**. |
| **ReadUShortArray([BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) reader)** | [ushort[]](https://docs.microsoft.com/en-us/dotnet/api/system.uint16) | Deserialises a **System.UInt16** array. |
| **ReadVector3([BinaryReader](https://docs.microsoft.com/en-us/dotnet/api/system.io.binaryreader) reader)** | [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) | Deserialises a **UnityEngine.Vector3**. |
| **WriteInt32Array([BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) writer, [int[]](https://docs.microsoft.com/en-us/dotnet/api/system.int32) array)** | void | Serialises an **System.Int32** array. |
| **WriteQuaternion([BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) writer, [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html) quaternion)** | void | Serialises a **UnityEngine.Quaternion**. |
| **WriteUShortArray([BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) writer, [ushort[]](https://docs.microsoft.com/en-us/dotnet/api/system.uint16) array)** | void | Serialises a **System.UInt16** array. |
| **WriteVector3([BinaryWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.binarywriter) writer, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) vector)** | void | Serialises a **UnityEngine.Vector3**. |


<br></br>
---
Created by [mddox](https://github.com/loxsmoke/mddox) on 14/10/2025