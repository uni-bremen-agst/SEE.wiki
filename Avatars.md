# How to integrate CC4 avatars

## Create and export the avatar in Reallusion Character Creator CC4

1. Create and configure your character in CC4. CC is installed on stvr1.informatik.uni-bremen.de. You need to add _Expression Wrinkles_. For the latter, select any of the available _Actor>Expression Wrinkles_ from the _Template_ item hierarchy in _Content_ on the left-hand side of the CC4 editor and drag and drop it onto your character.
1. Export your character as FBX via menu _File>Export>FBX>Clothed Character_. 
1. In the export dialog, select _Unity 3D_ as the _Target Tool Preset_. 
1. Choose _Mesh_ from _FBX Options_. 
1. Select _Delete Hidden Faces_ and (in CC4 also: _Use Subdivided Mesh_) from _Other Settings_. Deleting hidden faces improves rendering time as the hidden faces will not be seen anyway. According to Reallusion: "The subdivision feature with Character Creator 4 allows you to enhance the topology of your characters for smoother and more detailed final renders." (Note: This feature is no longer available in CC5.)
1. Click on the sun-like button at the top beside _Target Tool_Preset_ (the tooltip shows _Advanced Settings_). Another window with settings will appear on the right. There, you must activate the checkbox for _Mouth Open as Morph_. This will add the `Merged_Open_Mouth` blendshape, which is used for facial animation and allows you to open your mouth properly.
1. Press button _Export_ when done. 
1. Another dialog will show up, informing you that an exported character cannot be imported back. Press button _OK_. 
1. Save the exported data in the SEE/Unity in a newly created folder `Assets/Resources/Materials/CC4/<Name>` where `<Name>` is the name of your character.

You will have the following new items in the `Assets/Resources/Materials/CC4/<Name>`: `<Name>.Fbx`, `<Name>.json`, `<Name>_Importinfo.txt`, and a subfolder `textures` containing the textures of the character. These files should be checked in. 

![CC4 Export FBX dialog](images/CC4-Export.png)

You should add your Reallusion Character Creator (CC4/CC5) project file to the top-level directory `Reallusion` of our Git repository. This allows us to make changes later if necessary. These files will be stored in our Git LFS.

Additional ressources:
* [Auto Setup for Unity](https://www.reallusion.com/auto-setup/unity/default.html) provided by Reallusion
* [Video on how to export to Unity and Auto Setup](https://www.youtube.com/watch?v=EwdMSC8UjSY)

# Import the avatar in SEE/Unity

The Unity Reallusion plugin for importing CC4 characters is already installed in SEE.

When Unity detects the newly added FBX data, it will open a dialog notifying you that it must mark textures as a normal map. Press button _Fix now_.

1. Import the character via menu _Reallusion>Import Characters_. The new character will then appear in grey in window _CC/iC Importer 3D_.
1. Select the new grey icon for the newly imported character. Then select the different quality features: _High Quality Materials_, _Parallel Eyes_, _Two Pass Hair_, and _WrinkleMaps_, _Enable Cloth Physics_, and _Enable Hair Physics_ in _Features_ as shown in the screenshot below. Use _Bake Custom Shaders_ and _Bake Separate Prefab_. Then press _Build Materials_. This will create the following new subfolders in `Assets/Resources/Materials/CC4/<Name>`: `Baked`, `<Name>.fbm`, `Materials`, `Meshes`, `Prefabs`, and `Settings`. A new prefab should appear in `Assets/Resources/Materials/CC4/<Name>/Prefabs/<Name>.prefab` where `<Name>` is the name of your character.

The imported files should be checked into our Git repository.

![CC/iC Importer 3D in Unity](images/CC4-Import.png)

# Create prefab variant for player

1. Right-click `Assets/Resources/Prefabs/CC4/BaseAvatar.prefab` and select _Create>Prefab Variant_ from the mouse menu. Give this new prefab variant the name `<Name>`.
1. In the window _CC/iC Importer 3D_, press button _Preview_, which is the top-most button on the right-hand side with an eye enclosed in a kind of box. Then a new scene will be opened with the new character. In the corresponding game-object hierarchy, copy all children of the top-most game object representing the character altogether (named `<Name>`). The avatar game object should be located in `RL_PreviewScenePrefab(Clone)/Preview Scene Container/Scene/Character Container/<Name>`.
1. Then open the newly created prefab variant `Assets/Resources/Prefabs/CC4/<Name>.prefab` and paste the copied game objects as direct children of the top-most game object in the hierarchy using menu _Edit>Paste Special/Paste As Child (Keep Local Transform)_ (or use key shortcut Ctrl-Shift-V). The prefab variant will inherit all necessary game objects and their components from the base avatar (the behaviour). The newly created and added game objects define the avatar's appearance.

![CC4 prefab](images/CC4-Prefab.png)
![Player prefab variant](images/Player-prefab-variant.png)

# Configure the prefab variant for player

Open the prefab variant for the new player avatar and select the top-most game object in the hierarchy. Then select the menu entry _SEE/Prepare CC5 Avatar_. This will automate the following steps, which are described below only for documentation purposes. You should not need to apply them manually.

## Configure texture streaming

The _SEE/Prepare CC5 Avatar_ command also enables mipmap streaming for imported 2D textures used by the avatar's renderer materials, including inactive child objects. Textures without mipmaps are left unchanged.

When runtime texture streaming is enabled, Unity loads the mip levels needed for the current camera view to reduce texture memory usage. The main menu's character preview enables runtime texture streaming automatically.

The original texture images and their asset GUIDs remain unchanged. The import setting is stored as `streamingMipmaps: 1` in each affected texture's `.meta` file. Check in these `.meta` changes together with the avatar assets.

## Configure the animator

* The _Avatar_ in _Animator_ component must be `<Name>Avatar`, which is contained in `Assets/Resources/Materials/CC4/<Name>/Prefabs/<Name>.Fbx`

![Settings for Animator component](images/Animator.png)

* Configure component _Look At IK_ by adding game object `<Name>/CC_Base_BoneRoot/CC_Base_Hip/CC_Base_Waist/CC_Base_Spine01/CC_Base_Spine02/CC_Base_NeckTwist01/CC_Base_NeckTwist02/CC_Base_Head` to attribute _Head_.

![Settings for Look at IK component](images/LookAtIK.png)

* Add a new empty game object `AimTransform` to the game-object hierarchy for the avatar under the path `<Name>/CC_Base_BoneRoot/CC_Base_Hip/CC_Base_Waist/CC_Base_Spine01/CC_Base_Spine02/CC_Base_R_Clavicle/CC_Base_R_Upperarm/CC_Base_R_Forearm/CC_Base_R_Hand/AimTransform` with local position = (0.0153701, 0.1400991, 0.03830782), local scale = (0.008820007, 0.008820003, 0.008820006), local rotation = (-86.34, 51.421, -51.463)`. This game object will be the _Aim Transform_ in component _Aim IK_. You could simply copy and paste it from an existing avatar prefab.
* Configure component _Aim IK_ by adding game object `AimTransform` create above to attribute _Aim Transform_. The _Bones_ are set as follows:

1. CC_Base_Spine01
1. CC_Base_Spine02
1. CC_Base_R_Clavicle
1. CC_Base_R_Upperarm
1. CC_Base_R_Forearm

![Settings for Aim IK component](images/AimIK.png)
![Settings of the Bones for Aim IK component](images/Bones.png)

Fix the References of the _FullBodyBipedIK_ component as follows (the bones must be in line of bones for the feet and hands). You can also remove _Element 2_ in the _Spine_ list removing the last entry _CC_Base_Spine02 (Transform)_.

![Settings for Full Body Biped IK component](images/FullBodyBipedIK.png)

* Turn off the toggle _Is Head_ in material _Std_Skin_Head_ of the game object _CC_Base_Body_. Otherwise the face skin will not be rendered in the Unity editor play mode under Linux.

![Turning off Is Head](images/IsHead.png)

## Configure SALSA Lipsync

[SALSA LipSync](https://crazyminnowstudio.com/docs/salsa-lip-sync/modules/overview/) provides facial animation features for our avatars. In particular, it integrates with our voice chat Dissonance such that the avatar's lips are synchronized with the spoken words. The following SALSA components are attached to the avatar:

* SALSA (Simple Automated LipSync Aproximation) is a realtime system for creating lip synchronization from audio input.
* EmoteR is an emote randomizer utility.
* Eyes is an eye and head tracking and random generation system.
* SilenceAnalyzer aims to increase the perceived accuracy of SALSA's automated lipsync processing. 
* QueueProcessor coordinates the SALSA LipSync suite. It will keep track of the activating and deactivating animations and resolve any conflicts to prevent jittery fighting over what an animation should be doing.
* SalsaDissonanceLink connects the Dissonance audio system to the lip sync system of SALSA to provide real-time lip synchronisation for other speakers in the VoIP session.

There are [video tutorials](https://www.youtube.com/user/CrazyMinnowStudio/videos) on SALSA.

Luckily, there is a one-click configuration of all settings. 

* Select the root game object of the avatar.
* Then select the menu _GameObject>Grazy Minnow Studio>SALSA LipSync>One-Clicks>Reallusion>CC4_.

![One-click configuration of SALSA](images/one-click-salsa.png)

After the one-click setup of SALSA, you need to make the following further adjustments:

* In component SALSA under _References_, set _Audio Source_ to _None_.
* In component SALSA under _References_, toggle on _Use External Analysis_.
* Remove component _Audio Source_ from the avatar.

![Adjustments to component SALSA](images/Salsa.png)

## Configure FACSvatar

For [FACSvatar](https://facsvatar.readthedocs.io/en/latest/getting_started/how_to_use.html) to work correctly, specific components must be added to the avatar.

### FACSnimator Script
The FACSnimator script must be added to the avatar. The script is located under `Assets/Plugins/FACSvatar/FACSnimator.cs`.

It should be attached to the `CC_BaseBody` GameObject of the avatar.

### Head Rotator Bone Script
The Head Rotator Bone script must be added to the avatar. The script is located under `Assets/Plugins/FACSvatar/HeadRotatorBone.cs`.

It should be attached to `CC_Base_BoneRoot` GameObject of the avatar.

The following GameObjects must be referenced:
* Joint Obj_head: `CC_Base_Head`
* Joint Obj_neck: `CC_Base_NeckTwist02`

# Configure the scenes

## Scene _SEEStart_

1. Open scene _SEEStart_.
1. Select game object _NetworkManager_ in the hierarchy.
1. Double click attribute _Network Prefabs List_ in the component _Network Manager_.
1. Add a new entry _NetworkPrefabs_ for the new player prefab variant `Assets/Resources/Prefabs/CC4/<Name>.prefab`. We order the characters first by gender: first males, then females. At the second level (within a gender group), we order by name.

![Settings for the Network Prefabs List](images/NetworkPrefabsList.png)

## Scene _SEENewWorld_

1. Open scene _SEENewWorld_.
1. Select game object _Server_ in the hierarchy.
1. Add a new element for _Player Spawns_ in component _Player Spawner_ for the new player prefab variant `Assets/Resources/Prefabs/CC4/<Name>.prefab`. Adjust _Position_ and _Rotation_ as needed. We order the characters first by gender: first males, then females. At the second level (within a gender group), we order by name.

Important note: The order of the player prefabs in the _Network Prefabs List_ of scene _SEEStart_ and the _Player Spawns_ in scene _SEENewWorld_ must be identical.

![Settings for the Player Spawner in the scene](images/PlayerSpawnerSettings.png)

# Adjust the source code

* Add the name of the prefab `<Name>` to list `Prefabs` in script `PlayerSpawner.cs`. 
* Add an entry to the assignment to `playerSpawns` in `Awake()` must be added. The number of elements in `Prefabs` must be identical to the number of elements on the right-hand side of the assignment to `playerSpawns` in `Awake()`.

These settings become effective only if component _Player Spawner_ of game object _Server_ in scene _SEENewWorld_ gets reset.

Important note: The order of the player prefabs in this list and the _Network Prefabs List_ of scene _SEEStart_ must be identical.

![Settings for the PlayerSpawner source code](images/PlayerSpawnerCode.png)
