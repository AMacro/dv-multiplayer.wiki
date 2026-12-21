# Custom Characters (Modding SDK)

The **Multiplayer Character SDK** allows players and modders to create custom characters by importing models into the Unity Editor and exporting them as asset packs that can be loaded by Multiplayer Mod. The SDK works similarly to Custom Car Loader, though it is greatly simplified in scope.

## Features
* **Multi-character projects:** Create multiple characters within a single Unity project - no need to set up a separate project for each one.
* **Flexible exporting:** Export characters individually or in bulk (all characters at once as separate asset packs).
* **Built-in character scripts:** Access the same scripts used by default characters, including auto-blink and wind physics for hair and clothing.
* **Built-in animations:** Use the default character animations (idle, walking, jumping, crouching, sitting, and swimming).
* **Custom animation support:** Override the defaults with your own custom animations and animation controllers.

## Limitations
* **No custom scripts:** Custom C# scripts are not supported and will not be added for security reasons (models are automatically copied to all players).
* **No extra customisations:** Additional per-character customisation options (clothing sets, skins, etc.) are not currently supported.
* **Humanoid rigs only:** All character models must use a **Humanoid** rig.
* **Standard movement sets only:** Movement animations are restricted to existing character actions—you cannot add custom sequences or emotes.

## Prerequisites
* [Unity Hub](https://docs.unity.com/en-us/hub/install-hub)
* [Unity 2019.4 LTS (2019.4.41f2)](https://unity.com/releases/editor/whats-new/2019.4.41f2)
* A basic understanding of importing models into Unity
* A source for human character models, such as:
  * 3D modeling software (e.g., Blender)
  * [MakeHuman](https://static.makehumancommunity.org/makehuman/index.html)
  * [Mixamo](https://www.mixamo.com/) or similar free-use model repositories

> [!IMPORTANT]
> When using third-party models, always ensure you have permission to distribute the model as a compiled asset and comply with all license requirements.