# Declaring Compatibility
All mods start with an ‘Undefined’ compatibility state and can then declare their compatibility through their `Info.json` or an API call. There are a handful of hard-coded states for some known mods, however, these can be overridden.

Current hard-coded compatibility states:
* RuntimeUnityEditor – Client
* Booklet Organizer – Host
* Remote Dispatch – Client
* DV Discord Presence Mod – Client
* Comms Radio API – Client
* DVLangHelper – Client
* LightingOverhaul – Client

If a mod declares compatibility through more than one method, precedence is as follows: API declaration > `Info.json` declaration > hard-coded declaration > `Undefined`.

### Info.json Method
Mods not requiring API usage should add a `MultiplayerCompatibility` entry to their `Info.json`.
This entry and its value are case-sensitive. See XX for possible values and their meanings.

Example for a mod that does not work with Multiplayer:

```json
{
    "Id":  "MyMod",
    "Version":  "1.0.0.0",
    "DisplayName":  "My Awesome Mod",
    "EntryMethod":  "MyMod.MyMod.Load",
    "MultiplayerCompatibility": "Incompatible"
}
```

### Programmatically
Mods referencing the API should call `IMultiplayerAPI.SetModCompatibility()` and pass in the mod's `ModEntry.Info.Id` and compatibility state.
See XX for possible values and their meanings.

Example for a mod required on the host and all clients:

```cs
public static class MyMod
{
    public static UnityModManager.ModEntry ModEntry;

    public static bool Load(UnityModManager.ModEntry modEntry)
    {
        ModEntry = modEntry;
        
        // Your mod initialisation here
        // ...

        MultiplayerAPI.Instance.SetModCompatibility(ModEntry.Info.Id, MultiplayerCompatibility.All);

        return true;
    }
}
```