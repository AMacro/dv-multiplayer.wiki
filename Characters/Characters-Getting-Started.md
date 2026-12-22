This page guides you through setting up Unity and creating your first character in a **Multiplayer Character SDK** project. This example builds a bare-bones avatar to demonstrate the minimum steps required.

---

## 1. Installing Unity
1. Download [Unity Hub](https://docs.unity.com/en-us/hub/install-hub).
2. Run the installer.
3. Launch Unity Hub and sign in (create an account if required).
4. Download [Unity 2019.4 LTS (2019.4.41f2)](https://unity.com/releases/editor/whats-new/2019.4.41f2); it is critical that this exact version is installed.
   Clicking the **Install** button on the Unity archive page will automatically open Unity Hub and begin the installation.
5. Ensure **Windows Build Support** is enabled during installation.

---

## 2. Download the SDK
Download the **Multiplayer Character SDK** Unity Package from [Nexus Mods](https://www.nexusmods.com/derailvalley/mods/1932) or from the [Releases](/releases?q=SDK&expanded=true) page. You will import this package after creating your project.

---

## 3. Create a New Project
1. Open **Unity Hub**, go to the **Projects** tab, and click **New project**.
2. Set the **Editor version** to **2019.4.41f2 LTS**.
3. Choose the **3D (Built-In Render Pipeline)** template. *(If it is not visible, change the template filter dropdown to **All**.)*

   ![New project](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/New-Project.png)

4. Enter a project name (e.g., `DV MP Characters`), choose a save folder, and click **Create project**.
5. Once the Unity Editor finishes loading, go to **Assets > Import Package > Custom Package...** in the top menu bar.
6. Select the `Multiplayer Character SDK` `.unitypackage` file you downloaded earlier.
7. Click **All**, then click **Import**.

   ![Import Unity Package](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Import-Package.png)

8. Set up your project's folder structure inside `Assets`. Recommended folders include:
   * `Character Prefabs`
   * `Models`
   * `Textures`
   * `Animations` (if you are going to use custom animations)

---

## 4. Importing Your Model

### Textures & Materials
1. Import your 3D model by dragging and dropping the file (usually `.fbx`) into the `Models` folder.
2. If your textures are separate image files: drag them into your `Textures` folder.\
If they are embedded inside the model:
   1. Select the model in the **Project** window.
   2. Open the **Materials** tab in the **Inspector**.
   3. Click **Extract Textures...** and select your `Textures` folder.

   ![Extract Textures](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Extract-Textures.png)

### Import Settings & Rig Setup
1. With the model still selected in the **Project** window, switch to the **Rig** tab in the **Inspector**.
2. Change **Animation Type** to **Humanoid** and click **Apply**.
3. Click **Configure...** to verify that Unity mapped your model's bones properly (all required bones should appear green), then click **Done**.


> [!WARNING]
> If your model's **Animation Type** is left on *Generic* or *Legacy*, animations will not play in-game. Always confirm it is set to **Humanoid**.

   ![Model Tab](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Model-Model.png)  ![Rig Tab](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Model-Rig.png)


---

## 5. Creating a Character
1. In the top menu bar, select **Multiplayer SDK > New Character**.

   ![Multiplayer SDK > New Character](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/New-Character.png)

2. Enter a **Character Name**; this is the display name shown in the in-game character selector.
3. Enter a **Character ID**; this must be unique across all custom characters. Prefix it with your username to avoid conflicts (e.g., `macka_simon`).

   ![Create New Character Dialogue](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/New-Character-Dialogue.png)
   ![In-Game Selector](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/In-Game-Selector.png)

4. *(Optional)* If you have already imported your model into `Assets`, assign it to **Character Model** now to skip the manual setup steps below.
5. *(Optional)* If your model comes with a license that must be distributed with the asset bundle, click **Browse...** next to **License File (1MB Max)** to attach it. Only `.txt`, `.md`, and `.pdf` files are supported.

   ![Optional Model and License](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/New-Character-Optional.png)

6. Click **Choose Folder & Create Prefab** and save it in your `Character Prefabs` folder. A new prefab will be generated using your Character ID (e.g., `macka_simon.prefab`) and will open automatically.

### Manual Setup
This section only applies if you left **Character Model** blank in **Section 5**. If your character was set up automatically, skip ahead to [**Scaling Your Character**](#Scaling-Your-Character).

1. Drag your character model from the **Project** window into the **Hierarchy**, placing it as a child beneath the root object (e.g., `macka_simon`).
2. Select your model in the **Hierarchy**, click **Add Component** in the **Inspector**, and add an **Animator** component.
3. Configure the **Animator** component:
   * **Controller:** Set to `DefaultController` (included with the Multiplayer Character SDK).
   * **Avatar:** Set to your model's Avatar (e.g., `modelPete`).
   * **Apply Root Motion:** Leave unticked.
   * **Update Mode:** Set to **Normal**.
   * **Culling Mode:** Set to **Cull Completely**.

   ![Add an Animator component](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Adding-Animator.png)

4. Select the root object (e.g., `macka_simon`) in the **Hierarchy**.
5. Drag your model object from the **Hierarchy** and drop it onto the **Animation Handler** component's **Animator** field.

   ![Setting the Animator](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Setting-Animator.png)

### Scaling Your Character
1. With the root object selected in the **Hierarchy**, ensure **Gizmos** is enabled in the top-right corner of the **Scene** view to display the height guides (**1.75m** recommended head height, **1.62m** recommended eye level).

   ![Enabling Scaling Guides](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Scaling-Guides.png)

2. If your model does not roughly align with the height guides, select the child model object (e.g., `modelPete`) in the **Hierarchy** and adjust its **Scale** in the **Inspector** until its head and eyes line up with the markers.

> [!WARNING]
> Do **not** adjust the scale of the root object (e.g., `macka_simon`)—only adjust the child model's scale.

   ![Rescaled Model](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Rescaled-Model.png)

---

## 6. Exporting Your Character
Once your character is set up and scaled, export it to test in-game:

1. Exit Prefab Mode, ensuring your changes are saved (or verify **Auto Save** is ticked).
2. **To export all characters at once** (or if your project only has one character):
   * Select **Multiplayer SDK > Export All Characters** from the top menu bar. Every character in the project will be exported along with its license file (if applicable).
3. **To export a single character** from a multi-character project:
   * Select the specific character prefab in the **Project** window.
   * Select **Multiplayer SDK > Export Single Character** from the top menu bar.

> [!NOTE]
> The exporter will automatically detect your Derail Valley installation and output the character(s) directly into `Mods\Multiplayer\Characters`. If the folder does not exist or cannot be detected automatically, a folder browser will open so you can choose the export location manually.

   ![Exporting Character](https://github.com/AMacro/dv-multiplayer/wiki/Characters/images/Export.png)

