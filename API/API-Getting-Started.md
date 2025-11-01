# The Basics
Before using the Multiplayer Mod API it is important to understand some basic concepts Multiplayer Mod uses and the recommended design patterns for working with Multiplayer Mod.

## Multiplayer Architecture
Multiplayer mod is split into two parts, 'host' and 'client'. The host's role is to coordinate the game, keeping all players in sync and to act as a central repository for game saves, including storing the save data of all players. The client's role is to represent a single player, receiving state information from the server and setting the player's game accordingly. The client is also required to notify the the host of any actions a player has taken or wishes to take, e.g. starting a locomotive, completing a job, unloading cargo, etc.

For a multiplayer session to work, there must be at least one host and zero or more clients. For a standard/self-hosted game, the host will run both a host instance and a client instance. For a dedicated server (not yet implemented), only a host instance will be present.

### Network Ids
To synchronise objects across players/clients, each object to be synchronised is given a network ID (NetId). NetIds are unique for the object *type*, but are *not* globally unique, i.e. a `TrainCar`, `Job` and `RailTrack` can all have a NetId of '1'; this means the NetId alone is insufficient for identifying the object.

The host and clients exchange network messages to synchronise states and events; the NetIds are used in these messages to identify the object to be created, updated, or destroyed. 

### Communication / Transport Layer
Steam's Networking Sockets are used to allow clients and the host to communicate and exchange the messages. All clients connect to the host via these sockets, including the 'local client' on a self-hosted game. Clients do not communicate with each other directly, they send messages/packets to the host. The host will validate the packet and either reject it  or accept and processes the message; in some instances, the host simply relays/forwards the message to other clients.

## Server-authoritative Model
Most synchronised objects have been designed to be 'server-authoritative'. It is recommended that your mod follows the same design pattern.

### Host
* Assignings NetIds to synchronised objects when they are created\
e.g. `TrainCar`, `ItemBase`, `Job`, `Task`, `Player`, etc.
* Sends creation and deletion events to clients
* Sends state updates and RPCs to clients
* Receives requests from clients to perform an action\
e.g. rerail a `TrainCar`, take/complete a `Job`  

### Clients
* Instantiate objects as directed by the server, assigning the NetId the server has provided.
* Should not instantiate objects, unless instructed to do so by the server. i.e. a client should not spawn a `TrainCar` unless the server has instructed it to do so.
* Should send a request to the server to perform an action (e.g. spawning a car, rerailing a carriage, loading/unloading cargo, etc.); the server should validate the action, and if appropriate, carry it out.

  Where local feedback (e.g. sound, rerailment, etc.) is expected, the client should await a response (with suitable time-out) to determine if the action was successful before providing appropriate feedback

## Network Messages / Packets
Packets are used to send data, object states, events and RPCs across the network. Each packet can be uniquely defined for its purpose, for example, when a player connects your mod may send a `ClientboundMyModSettingsPacket` packet from the server to the new player; upon receiving the packet, your mod on the client side will validate and adopt the settings.

The server and clients *must* register a listener for any packets they may receive. Failing to register a listener for a packet can result in loss of synchronisation if an unregistered packet is received.

The server can send a packet to an individual client, broadcast to all clients or broadcast to all clients, excluding one optionally nominated client. When sending broadcast packets (`SendPacketToAll()` and `SendSerializablePacketToAll()`), the packet will be sent to/received by the local client, unless the `excludeSelf` parameter is set, or the local client is specified in the `excludePlayer` parameter.

Clients can only send packets to the server. It is up to the server to process and/or forward the packet as required.

The Multiplayer API provides two interface classes for defining your custom packets, `IPacket` for simple packets using standard data types and `ISerializablePacket` for complex packets. For more information see [Sending and Receiving Packets](Networking)

Packets inheriting from `IPacket` will automatically be serialised and deserialised, while packets inheriting from `ISerializablePacket` require you to provide your own serialisation and deserialisation routines.

## Network/Sim Ticks
MonoBehaviours call `Update()` as fast as the player's frame rate will allow, i.e. with a frame rate of 60fps, `Update()` will be called 60 times per second. This causes two issues for Multiplayer, the first being each client will likely have a different frame rate, the second being high frame rates will result in many network updates and may flood connections with unnecessary traffic.

Multiplayer mod implements a tick system to help keep everything in sync, regardless of each player's frame rate.

The client and the server generate 24 network ticks per second, with a tick occuring on average every 41.6 ms.

Various components of the Multiplayer mod subscribe to the `OnTick` event and use this to dispatch updates to clients or the server.

# Project Setup
Setting up your project to consume the API requires several key steps:
1. Decide how you will load and consume the API
2. Add a reference to the Multiplayer Mod API
3. Register your mod's compatibility
4. Setup callbacks for `ServerStarted`, `ClientStarted`, `ServerStopped` and `ClientStopped` events
5. Setup callbacks for auxiliary events, e.g. player connection, packet arrival, sim ticks, etc.
   
## Loading the API

Choose how the your mod will check for Multiplayer and consume the API
   * If your mod does not need to apply patches before Multiplayer, update your `info.json` to include a `LoadAfter` to ensure Multiplayer Mod has loaded and initialised the correct version of `MultiplayerAPI.dll`:
        ```json
        {
            "Id":  "MyMod",
            // other parameters...
            "LoadAfter":  ["Multiplayer"]
        }
        ```
   * If your mod does need to apply patches before Multiplayer has loaded and initialised you will need to use `UnityModManager.ModEntry` to check for Multiplayer and initialise the API
  
### Static Linking


### Dynamic Linking with Reflection

### Static Linking with Shim

## Referencing the API
* Add the Multiplayer Mod API [NuGet package]() through your package manager\
     Or
   * Add a reference to `MultiplayerAPI.dll` in the Multiplayer Mod folder (usually `C:\Program Files (x86)\Steam\steamapps\common\Derail Valley\Mods\Multiplayer\`)

## Registering Compatibility

## Setting up Server and Client Callbacks

* When the `ServerStarted` event is triggered, the server should :
     * Register for `PlayerConnected`/`PlayerDisconnected` events if the server needs to be aware of a new client joining or a client disconnecting
     * Register for `PlayerReady` events if the server needs to do anything once the client's world has finished loading
     * Register for `OnTick` events if messages need to be sent periodically
     * Register any custom packets the server may receive (these should be the packets your mod will receive from the client(s))
     * Register any custom chat commands
     * Register any custom chat filters
   * When the `ClientStarted` event is triggered, the client should:
     * Register for `PlayerConnected`/`PlayerDisconnected` events if the client needs to be aware of another player connecting
     * Register for `OnTick` events if messages need to be sent periodically
     * Register any custom packets the client may receive (these should be the packets your mod will receive from the server)
     * Register a 'ReadyBlock' to prevent the game state sync from starting until your mod has loaded all assets and received any settings/states required

### Registering for Player Connect/Disconnect Events

### Registering for Player Ready Events (Server Only)

### Registering for Other Events