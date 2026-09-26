# Cinemachines scene

## What a Cinemachines scene is for

A Cinemachines scene is one piece of filming: the apparatus behind a single video you mean to record.

The Unity scene holds the subject — the code city and whatever else is being shown. A Cinemachines scene holds everything that exists only in order to film that subject: the cameras, the paths they travel, the points they look at, and the timeline saying which camera is live at which moment. Keeping the two apart has three consequences worth knowing:

* The Unity scene stays free of filming apparatus, so nobody working on the city has to pick their way around cameras and splines.
* Several of them can sit side by side under one Cinemachines root, each its own take on the same city, recorded one after another. That is why they are numbered *Scene0*, *Scene1* and so on, and why you can give each a name of your own.
* Everything a Cinemachines scene holds is tagged *EditorOnly*, so none of it reaches a build. A scene is a tool for making a video, not part of what is shipped.

Each scene also owns a folder in the project, where its timeline and its signals are kept. Deleting the scene deletes that folder, which is why deletion asks first.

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

A spline is the route a camera travels; see [Creating and modifying a spline](CinemachinesCreateSpline) for what one is for and how to draw it.

Select the scene game object and press **Create Spline**. A new game object is created with a *SplineContainer* component attached.

## Creating a signal

A signal is a cue on the timeline: *at this moment, do that*.

The timeline moves cameras by itself, but it cannot know what else a shot needs of the world around it — a city to begin its evolution, a light to come on, a label to appear, a door to open. A signal marks the instant at which something is to happen, and a receiver on the object concerned says what that something is. Because the cue sits on the timeline rather than in a script, its timing is something you drag with the mouse and see against the rest of the shot, rather than a number you guess at and recompile.

[Signals](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.SignalAsset.html) are therefore how a video stops being only camerawork and starts driving the scene it films.

Press **Create Signal** in the *CinemachinesScene* component to create one; it is stored in the folder of the scene. Here too a suffix may be given, in the **Suffix for Object** field, which makes the signal easier to find in a drop-down menu.

A signal can then be placed on the signal track of a timeline, where it invokes the function assigned to it as the timeline reaches it.

## Creating a focus object

A focus object is a marker for the camera to look at.

A camera aims at whatever its **Tracking Target** or **Look At Target** names, and often no object in the scene is the right thing to name. You may want the camera to hold on the gap between two buildings, on a point that drifts across the city as the shot proceeds, or on somewhere with nothing there at all. A focus object is an empty game object you put where the attention should be, and then point the camera at it.

Two things follow from its being an ordinary object. You can move it, and the subject of the shot moves with it — which is easier to judge than editing the camera's offsets. And you can animate it on the timeline, so that the camera's attention travels independently of the camera itself: a shot can hold still while what it watches moves, or move while what it watches holds still.

Press **Create Focus Object** in the *CinemachinesScene* component. The new object appears under *FocusObjects* in the scene. Unlike the other things created here it is not selected afterwards, so that you can create several in a row and place them at your leisure.

<!-- navigation -->

---

← [Setting up Cinemachines](CinemachinesInitialSetup) | [Overview](CinemachinesIndex) | [Using the Timeline window](CinemachinesTimeline) →
