# [[Home]]

# [[Mod Users|User-Home]]

<details>
    <summary>[[Installing|User-Installation]]</summary>

* [[Prerequisites|User-Installation#Prerequisites]]
* [[Installing Unity Mod Manager|User-Installation#Install-Unity-Mod-Manager]]
  * [[Downloading|User-Installation#step-1-download-unity-mod-manager]]
  * [[Install to Derail Valley|User-Installation#step-2-install-umm-into-derail-valley]]
  * [[Verify Installation|User-Installation#step-3-Verify-UMM-Installation]]
* [[Installing Multiplayer Mod|User-Installation#installing-multiplayer-mod]]
  * [[Downloading|User-Installation#step-1-download-the-multiplayer-mod]]
  * [[Install Multiplayer Mod|User-Installation#step-2-install-the-multiplayer-mod]]
  * [[Verify Installation|User-Installation#step-3-verify-installation]]
* [[Updating Multiplayer Mod|User-Installation#updating-the-multiplayer-mod]]
  * [[Installing the Update|User-Installation#installing-the-update]]
</details>

<details>
    <summary>[[Hosting|User-Hosting]]</summary>

* [[Network Configuration|User-Hosting#network-configuration]]
* [[Setting Up Your Game|User-Hosting#setting-up-your-game]]
* [[Port Forwarding|User-Hosting#Port-Forwarding]]
  * [[Finding Your IP Address|User-Hosting#Finding-Your-IP-Address]]
* [[Need More Help?|User-Hosting#need-more-help]]
</details>

<details>
    <summary>[[Joining a Game|User-Joining]]</summary>

</details>

<details>
    <summary>[[Mod Compatibility|User-Compatibility]]</summary>

* [[Compatibility Categories|User-Compatibility#Compatibility-Categories]]
* [[Compatible Mods|User-Compatibility#compatible-mods]]
* [[Partially Compatible Mods|User-Compatibility#partially-compatible-mods]]
* [[Incompatible Mods|User-Compatibility#incompatible-mods]]
* [[Reporting Compatibility|User-Compatibility#reporting-compatibility]]
</details>

---

# [[Mod Developers|API-Overview]]

<details>
    <summary>[[API Overview|API-Overview]]</summary>

* [[Introduction|API-Overview#introduction]]
* [[Why use the API?|API-Overview#Why-use-the-API]]
* [[Using the API|API-Overview#Using-the-API]]
</details>

<details>
    <summary>[[Getting Started|API-Getting-Started]]</summary>

### [[The Basics|API-Getting-Started]]
* [[Multiplayer Architecture|API-Getting-Started#Multiplayer-Architecture]]
* [[Server-authoritative Model|API-Getting-Started#Server-authoritative-Model]]
* [[Host|API-Getting-Started#Host]]
* [[Clients|API-Getting-Started#Clients]]
* [[Network Messages / Packets|API-Getting-Started#network-messages--packets]]
* [[Network/Sim Ticks|API-Getting-Started#networksim-ticks]]

### [[Project Setup|API-Getting-Started#Project-Setup]]
* [[Choose Your Implementation Method|API-Getting-Started#choose-your-implementation-method]]
* [[Implementation Methods|API-Getting-Started#implementation-methods]]
* [[Register Your Mod's Compatibility State|API-Getting-Started#register-your-mods-compatibility-state]]
* [[Setup Callbacks for Client/Server Start/Stop|API-Getting-Started#setup-callbacks-for-clientserver-startstop]]
* [[Define Custom Packets|API-Getting-Started#define-custom-packets]]
* [[Setup Callbacks for Auxiliary Events|API-Getting-Started#setup-callbacks-for-auxiliary-events]]
</details>

<details>
    <summary>Guides</summary>

### [[Compatibility|API-Compatibility]]
* [[Hardcoded States|API-Compatibility#hardcoded-states]]
* [[Info.json Method|API-Compatibility#infojson-method]]
* [[Programmatically|API-Compatibility#programmatically]]

### [[Packets|API-Packets]]
* [[The Basics|API-Packets#the-basics]]
* [[Packet Naming Conventions|API-Packets#packet-naming-conventions]]
* **Defining Packets**
  * [[IPacket|API-Packets#ipacket]]
  * [[ISerializablePacket|API-Packets#iserializablepacket]]
* **Registering Packet Listeners**
  * [[Server-side Registration|API-Packets#server-side-registration]]
  * [[Client-side Registration|API-Packets#client-side-registration]]
* **Sending Packets**
  * [[From Server to Client(s)|API-Packets#from-server-to-clients]]
  * [[From Client to Server|API-Packets#from-client-to-server]]

### [[Job.Task Serialization|API-Tasks]]
* [[The Basics|API-Tasks#the-basics]]
* [[Writing a Serialiser/Deserialiser|API-Tasks#writing-a-tasknetworkdata-serialiserdeserialiser]]
* **Examples**
  * [[WarehouseTask|API-Tasks#warehousetask-example]]
  * [[SequentialTasks|API-Tasks#sequentialtasks-example]]
</details>

<details>
    <summary>[[API Reference|API-Reference]]</summary>

* [[MultiplayerAPI|API-Reference#multiplayerapi]]
* [[IMultiplayerAPI|API-Reference#imultiplayerapi]]
* [[IServer|API-Reference#iserver]]
* [[IClient|API-Reference#iclient]]
* [[IPlayer|API-Reference#iplayer]]
* [[INetIdProvider|API-Reference#inetidprovider]]
* [[IPacket|API-Reference#ipacket]]
* [[ISerializablePacket|API-Reference#iserializablepacket]]
* [[TaskNetworkData|API-Reference#tasknetworkdata]]
* [[MultiplayerCompatibility|API-Reference#multiplayercompatibility]]
* [[Delegates & Extensions|API-Reference#chatcommandcallback-delegate-class]]
</details>