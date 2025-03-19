# How to integrate CC4 avatars

## Create and export the avatar in Reallusion Character Creator CC4

1. Create and configure your character in CC4. CC is installed on stvr1.informatik.uni-bremen.de. You need to add _Expression Wrinkles_. For the latter, select any of the available _Actor>Expression Wrinkles_ from the _Template_ item hierarchy in _Content_ on the left-hand side of the CC4 editor and drag and drop it onto your character.
1. Export your character as FBX. Select _Export>FBX>Clothed Character_ from the menu. In the export dialog, select _Unity 3D_ as the _Target Tool Preset_. Choose _Mesh_ from _FBX Options_. Select _Delete Hidden Faces_ and _Use Subdivided Mesh_ from _Other Settings_. Deleting hidden faces improves rendering time as the hidden faces will not be seen anyway. According to Reallusion: "The subdivision feature with Character Creator 4 allows you to enhance the topology of your characters for smoother and more detailed final renders." Press button _Export_ when done. Another dialog will show up, informing you that an exported character cannot be imported back. Press button _OK_. Save the exported data in the SEE/Unity in a newly created folder `Assets/Resources/Materials/CC4/<Name>` where `<Name>` is the name of your character. You will have the following new items in the `Assets/Resources/Materials/CC4/<Name>`: `<Name>.Fbx`, `<Name>.json`, `<Name>_Importinfo.txt`, and a subfolder `textures` containing the textures of the character.

![CC4 Export FBX dialog](images/CC4-Export.png)

Additional ressources:
* [Auto Setup for Unity](https://www.reallusion.com/auto-setup/unity/default.html) provided by Reallusion
* [Video on how to export to Unity and Auto Setup](https://www.youtube.com/watch?v=EwdMSC8UjSY)

# Import the avatar in SEE/Unity

The Unity Reallusion plugin for importing CC4 characters is already installed in SEE.

When Unity detects the newly added FBX data, it will open a dialog notifying you that it must mark textures as a normal map. Press button _Fix now_.

1. Import the character via menu _Reallusion>Import Characters_. The new character will then appear in grey in window _CC/iC Importer 3D_.
1. Select the new grey icon for the newly imported character. Then select the different quality features: _High Quality Materials_, _Parallel Eyes_, _Two Pass Hair_, and _WrinkleMaps_, _Enable Cloth Physics_, and _Enable Hair Physics_ in _Features_ as shown in the screenshot below. Use _Bake Custom Shaders_ and _Bake Separate Prefab_. Then press _Build Materials_. This will create the following new subfolders in `Assets/Resources/Materials/CC4/<Name>`: `Baked`, `<Name>.fbm`, `Materials`, `Meshes`, `Prefabs`, and `Settings`. A new prefab should appear in `Assets/Resources/Materials/CC4/<Name>/Prefabs/<Name>.prefab` where `<Name>` is the name of your character.

![CC/iC Importer 3D in Unity](images/CC4-Import.png)

# Create prefab variant for player

1. Right-click `Assets/Resources/Prefabs/CC4/BaseAvatar.prefab` and select _Create>Prefab Variant_ from the mouse menu. Give this new prefab variant the name `<Name>`.
1. In the window _CC/iC Importer 3D_, press button _Preview_, which is the top-most button on the right-hand side with an eye enclosed in a kind of box. Then a new scene will be opened with the new character. In the corresponding game-object hierarchy, copy all children of the top-most game object representing the character altogether (named `<Name>`).
1. Then open the newly created prefab variant `Assets/Resources/Prefabs/CC4/<Name>.prefab` and paste the copied game objects as direct children of the top-most game object in the hierarchy using menu _Edit>Paste Special/Paste As Child (Keep Local Transform)_ (or use key shortcut Ctrl-Shift-V). The prefab variant will inherit all necessary game objects and their components from the base avatar (the behaviour). The newly created and added game objects define the avatar's appearance.

![CC4 prefab](images/CC4-Prefab.png)
![Player prefab variant](images/Player-prefab-variant.png)

# Configure the prefab variant for player

1. Open the prefab variant for the new player avatar and select the top-most game object in the hierarchy.


