# Cinemachines scene

## What a Cinemachines scene is for

A Cinemachines scene is one piece of filming: the apparatus behind a single video you mean to record.

The Unity scene holds the subject — the code city and whatever else is being shown. A Cinemachines scene holds everything that exists only in order to film that subject: the cameras, the paths they travel, the points they look at, and the timeline saying which camera is live at which moment. Keeping the two apart has three consequences worth knowing:

* The Unity scene stays free of filming apparatus, so nobody working on the city has to pick their way around cameras and splines.
* Several of them can sit side by side under one Cinemachines root, each its own take on the same city, recorded one after another. That is why they are numbered *Scene0*, *Scene1* and so on, and why you can give each a name of your own.
* Everything a Cinemachines scene holds is tagged *EditorOnly*, so none of it reaches a build. A scene is a tool for making a video, not part of what is shipped.

Each scene also owns a folder in the project, where its timeline and its signals are kept. Deleting the scene deletes that folder, which is why deletion asks first.

## Creating a Cinemachines scene

Select the game object carrying the *Cinemachines Root* component and press **Add Scene**. This also creates the folder structure the scene needs in the project.

You may append a suffix to the name of the scene by typing it into the **Scene Name** field first.

The newly created scene GameObject will show up as a child of `CinemachinesRoot/Scenes`.

![A Cinemachines scene in the inspector](./images/cinemachines/cinemachines_scenes_root.jpg)

## How a scene is arranged

A scene sorts what it holds into four groups, which are created along with it:

* *Cameras* — the Cinemachine cameras of this scene.
* *Splines* — the routes they travel.
* *FocusObjects* — the markers they look at.
* *OtherObjects* — anything else the shot needs that is none of the above: a light to be switched on, a prop to be revealed, an object whose only part in the video is to be animated on the timeline.

The buttons described below fill the first three. Nothing fills *OtherObjects* for you; it is a place to put things yourself, so that everything belonging to one piece of filming stays together and disappears with it.

## Opening the timeline

Every scene owns one timeline, and the timeline is where the video is actually composed. Everything else the scene holds — the cameras, the routes they travel, the points they look at — stands ready without saying when it is wanted. The timeline says: which camera is live from which moment to which, how one gives way to the next, and at what instant a signal fires. It sets the length of the finished video as well, and it is what the Recorder reads when the video is written to a file.

A scene is built once; its timeline is revised until the shot is right. See [Using the Timeline window](CinemachinesTimeline) for how to work in it.

Select the newly created scene object in the hierarchy and press **Open Timeline** to open the timeline of the selected scene. A window opens with the scene's [TimelineAsset](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.TimelineAsset.html) selected and locked.

## Creating a Cinemachine camera

A Cinemachine camera positions the Cinemachine brain and controls its rotation, along with further properties such as the kind of camera, the field of view or focal length, and displacements.

To add one, select the scene it is to belong to and press **Add Camera**. You may give the camera a suffix as well, which makes it easier to pick out when filling the timeline with [Cinemachine shots](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/setup-timeline.html).

## Creating a spline

A spline is the route a camera travels; see [Creating and modifying a spline](CinemachinesCreateSpline) for what one is for and how to draw it.

Select the scene game object and press **Add Spline**. A new game object is created with a *SplineContainer* component attached.

As for all other game objects created by the buttons of the scene game object, you may give a spline a name if you wish.

## Creating a signal

A signal is a cue on the timeline: *at this moment, do that*.

The timeline moves cameras by itself, but it cannot know what else a shot needs of the world around it — a city to begin its evolution, a light to come on, a label to appear, a door to open. A signal marks the instant at which something is to happen, and a receiver on the object concerned says what that something is. Because the cue sits on the timeline rather than in a script, its timing is something you drag with the mouse and see against the rest of the shot, rather than a number you guess at and recompile.

[Signals](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.SignalAsset.html) are therefore how a video stops being only camerawork and starts driving the scene it films.

Press **Add Signal** in the *CinemachinesScene* component to create one; it is stored in the folder of the scene. Here too a suffix may be given, in the **Suffix for Object** field, which makes the signal easier to find in a drop-down menu. You may provide a name for the signal if you wish.

A signal can then be placed on the signal track of a timeline, where it invokes the function assigned to it as the timeline reaches it.

## Creating a focus object

A focus object is a marker for the camera to look at. Alternative to a newly created focus object, you could as well use an existing game object in the scene where the camera should look at. The focus objects created here are invisible empty game objects. After creation you can move them to the location where the camera should look at.

A camera aims at whatever its **Tracking Target** or **Look At Target** names, and often no object in the scene is the right thing to name. You may want the camera to hold on the gap between two buildings, on a point that drifts across the city as the shot proceeds, or on somewhere with nothing there at all. A focus object is an empty game object you put where the attention should be, and then point the camera at it.

Two things follow from its being an ordinary object. You can move it, and the subject of the shot moves with it — which is easier to judge than editing the camera's offsets. And you can animate it on the timeline, so that the camera's attention travels independently of the camera itself: a shot can hold still while what it watches moves, or move while what it watches holds still.

Press **Add Focus Object** in the *CinemachinesScene* component. The new object appears under *FocusObjects* in the scene. Unlike the other things created here it is not selected afterwards, so that you can create several in a row and place them at your leisure. You may provide a name for the focus object if you wish.

## Backing a scene up

**Backup Scene** writes the whole scene — its cameras, splines, focus objects and the rest — to a prefab, under `Assets/Resources/Prefabs/Cinemachines/Scenes`, named after the Unity scene and the Cinemachines scene together.

Two uses. It is a way of keeping a piece of filming you are happy with before reworking it, since each backup is written beside the last rather than over it. And it is how a piece of filming is carried to another Unity scene, or set up a second time in the same one.

To bring one back, select the Cinemachines root, choose the stored scene in its **Backup** field and press **Add Scene from Backup**.

To store a whole video rather than one of its scenes — which is what is wanted before a Unity scene is committed without any filming in it — back up the root instead. See [Backing up and restoring](CinemachinesBackupRestore).

References to objects outside the scene are dropped as the prefab is written — a camera tracking a particular building names a building of the Unity scene it was built in, and a prefab cannot hold that. The name is noted instead, and bringing the backup back looks it up: where the Unity scene you land in holds one object of that name, the reference is put back for you. Carried into a *different* Unity scene that has no such building, it cannot be, and you are told which cameras are left wanting a target. See [Backing up and restoring](CinemachinesBackupRestore).

The backup takes a copy of the scene's timeline and signals with it, stored beside the prefab, and bringing it back copies them into a folder of the restored scene's own. So a backup does not depend on the scene it was made from — deleting that scene afterwards leaves it whole — and a restored scene does not depend on the backup. Two scenes never share one folder, which would leave either of them able to delete the other's assets.

A backup lands under `Assets/Resources/Prefabs/Cinemachines/Scenes`, which git ignores, as it ignores the scene folders. The framework itself is in the repository; what you generate with it is yours and stays on your machine. Add one deliberately if you mean a colleague to have it.

## Deleting a scene

**Delete Scene** removes the scene from the hierarchy **and deletes its folder from the project**, timeline, signals and all. This cannot be undone, so it asks first, and the inspector names the folder that will go before you press anything.

A backup made beforehand is the only way back, and it is a way back: a backup carries its own copy of the timeline and the signals, so deleting the scene afterwards leaves it whole. Without one, the sequence goes with the folder.

To clear a Unity scene of its filming rather than dispose of a scene for good, delete the game objects from the hierarchy instead. That touches no asset at all. See [Backing up and restoring](CinemachinesBackupRestore).

<!-- navigation -->

---

← [Setting up Cinemachines](CinemachinesInitialSetup) | [Overview](CinemachinesIndex) | [Using the Timeline window](CinemachinesTimeline) →
