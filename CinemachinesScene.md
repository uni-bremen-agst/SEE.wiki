# Cinemachines Scene

A Cinemachines Scene is a structure of GameObjects inside a Unity-Scene, which hold Objects like Splines, Cinemachine-Cameras, and tracking objects that are not part of the static Unity-Scene.

![Inspector View of the CinemachinesScenes](./images/cinemachines/cinemachines_scenes_root.jpg)

## Creating a Cinemachines Scene

In order to create a Cinemachines Scene, select the GameObject with the '*Cinemachines Root*'-Component and click the '*Create Scene*'-Button, which will also generate the required Folder-Structure in the Project.  
You also can add a Suffix to the Scenes name by entering Text into the *Scene Name* Text-Field.

## Open the Timeline

Opening the Timeline of the currently selected Scene can be done by clicking on the '*Open Timeline*'-Button. Doing so will open a pop-up window for the Timeline, with the Scene's [TimelineAsset](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.TimelineAsset.html) pre-selected and locked onto the Timeline.

## Creating a Cinemachine-Camera

Cinemachine-Cameras are used to set the Cinemachine-Brain to its Position, while also controlling the Rotation and additional Camera Properties like the type of the Camera, the FOV or focal length, displacements, etc.

To add a new Cinemachine-Camera to a CinemachinesScene, select the Scene to which you want to add a new Camera on, and select the '*Add new Camera*'-Button.  
The Camera can also have a Suffix added to its name, which helps to find the specific Camera, when filling the Timeline with [Cinemachine Shots](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/setup-timeline.html)

## Create new Spline

Different Film Techniques require the use of multiple different pathings.
These Pathings are handled by [Splines](https://docs.unity3d.com/Packages/com.unity.splines@2.8/manual/index.html).  

Selecting the Scene-GameObject, that was created when clicking on the '*Create Scene*'-Button, will give the option to create a new empty Spline from the Inspector.  
Clicking the '*Create Scene*'-Button will generate a new GameObject with a *SplineContainer*-Component attached.

## Creating a Signal

[Signals](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.SignalAsset.html) are used on a Timeline to invoke and execute a function of a GameObject or Asset.  

Inside the *CinemachinesScene*-Component, you can easily create a Signal, which will be stored inside the Scenes Folder.  
The Signal can also be give an optional Suffix to better find the Signal in a DropDown-Menu, which can be entered in the '*Suffix for Object*'-Text Field.

Signals can then be used on a Timelines Signal-Track, which then invoke the assigned Function when the Timeline reaches the signal.

