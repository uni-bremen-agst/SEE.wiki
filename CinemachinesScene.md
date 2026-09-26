# Cinemachines scene

A Cinemachines scene is a structure of game objects within a Unity scene. It holds the splines, Cinemachine cameras and tracking objects that are not part of the static Unity scene.

![Inspector View of the CinemachinesScenes](./images/cinemachines/cinemachines_scenes_root.jpg)

## Creating a Cinemachines scene

Select the game object carrying the *Cinemachines Root* component and press **Create new Scene**. This also creates the folder structure the scene needs in the project.

You may append a suffix to the name of the scene by typing it into the **Scene Name** field first.

## Opening the timeline

Select the newly created scene object in the hierarchy and press **Open Timeline** to open the timeline of the selected scene. A window opens with the scene's [TimelineAsset](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.TimelineAsset.html) selected and locked.

## Creating a Cinemachine camera

A Cinemachine camera positions the Cinemachine brain and controls its rotation, along with further properties such as the kind of camera, the field of view or focal length, and displacements.

To add one, select the scene it is to belong to and press **Add Camera**. You may give the camera a suffix as well, which makes it easier to pick out when filling the timeline with [Cinemachine shots](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/setup-timeline.html).

## Creating a spline

Different filming techniques call for different paths, and paths are described by [splines](https://docs.unity3d.com/Packages/com.unity.splines@2.8/manual/index.html).

Select the scene game object and press **Create Spline**. A new game object is created with a *SplineContainer* component attached.

## Creating a signal

[Signals](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.SignalAsset.html) are used on a timeline to invoke a function of a game object or an asset.

Press **Create Signal** in the *CinemachinesScene* component to create one; it is stored in the folder of the scene. Here too a suffix may be given, in the **Suffix for Object** field, which makes the signal easier to find in a drop-down menu.

A signal can then be placed on the signal track of a timeline, where it invokes the function assigned to it as the timeline reaches it.

<!-- navigation -->

---

← [Setting up Cinemachines](CinemachinesInitialSetup) | [Overview](CinemachinesIndex) | [Using the Timeline window](CinemachinesTimeline) →
