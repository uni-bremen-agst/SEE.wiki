# How to integrate CC4 avatars

## Create and export the avatar in Reallusion Character Creator CC4

1. Create and configure your character in CC4. CC is installed on stvr1.informatik.uni-bremen.de. You need to add _Expression Wrinkles_. For the latter, select any of the available _Actor>Expression Wrinkles_ from the _Template_ item hierarchy in _Content_ on the left-hand side of the CC4 editor and drag and drop it onto your character.
1. Export your character as FBX. Select _Export>FBX>Clothed Character_ from the menu. In the export dialog, select _Unity 3D_ as the _Target Tool Preset_. Choose _Mesh_ from _FBX Options_. Select _Delete Hidden Faces_ and _Use Subdivided Mesh_ from _Other Settings_. Deleting hidden faces improves rendering time as the hidden faces will not be seen anyway. According to Reallusion: "The subdivision feature with Character Creator 4 allows you to enhance the topology of your characters for smoother and more detailed final renders." Press button _Export_ when done. Another dialog will show up, informing you that an exported character cannot be imported back. Press button _OK_. Save the exported data in the SEE/Unity folder `Assets/Resources/Prefabs/Players/CC4/FBX/<Name>` where `<Name>` is the name of your character.

![CC4 Export FBX dialog](images/CC4-Export.png)

Additional ressources:
* [Auto Setup for Unity](https://www.reallusion.com/auto-setup/unity/default.html) provided by Reallusion
* [Video on how to export to Unity and Auto Setup](https://www.youtube.com/watch?v=EwdMSC8UjSY)

