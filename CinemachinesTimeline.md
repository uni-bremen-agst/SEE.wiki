# Using the Unity timeline

The timeline is where a Cinemachines scene becomes a video. It says which camera is live at which moment, how one gives way to the next, and when anything else in the shot is to happen.

This page covers the parts of Unity's timeline the framework leans on. The [Unity documentation](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/manual/index.html) covers the rest.

## Opening the window

The timeline window opens from the menu bar under *Window* → *Sequencing* → *Timeline*.

Alternatively, select the Cinemachines scene whose timeline you want in the hierarchy and press **Open Timeline**. The window then opens with that scene's timeline selected and locked, so that selecting something else does not change what the window shows.

When a new Cinemachines scene is created, its timeline opens this way of its own accord.

> [!NOTE]
> The lock earns its keep. Filling a timeline means selecting cameras, splines and objects constantly, and an unlocked window follows every selection, so the timeline you were working on keeps disappearing. Leave it locked; the lock button at the top right of the window releases it when you want a different one.

## What a timeline is made of

![An example timeline of a Cinemachines scene](./images/cinemachines/cinemachines_timeline_example.png)

A timeline is a set of **tracks** drawn one above the other against a common ruler of time. A track carries either **clips**, which have a start and an end, or **markers**, which are single instants. The **playhead** is the vertical line saying which moment the scene is showing; dragging it moves the whole scene to that moment, cameras included, without the game running.

The length of the timeline is the length of the video. By default it ends with the last clip on it. Selecting the timeline asset shows **Duration Mode** in the inspector, where *Fixed Length* and the **Duration** beside it set an end of your own instead — for a video that is to run on past the last shot, or to stop before it. **Frame Rate** sits in the same place, and is worth settling before anything is recorded.

Every track drives one object, named in the column on the left. The track's type says *what kind* of thing it drives; binding it says *which one*. A `Cinemachine Track` drives a `Cinemachine Brain`, a `Signal Track` a `Signal Receiver`, an `Activation Track` a game object, an `Animation Track` an `Animator`.

To bind a track, drag the object from the hierarchy into the field beneath the track's name in the left-hand column, or click that field and choose from the list it drops down. Only what the track drives is accepted, so a `Cinemachine Track` will take a brain and nothing else.

> [!NOTE]
> Bindings are not kept in the timeline asset. They live on the `Playable Director` component of the scene game object, which is why the same timeline can be pointed at different objects in different Unity scenes — and why a track whose binding has been emptied does nothing at all, without complaining.

The timeline of a newly created scene is empty. Every track on it is one you add, from the **+** button at the top left of the window or by right-clicking the empty track area; each kind appears in that menu under its own name.

## Cutting between cameras

This is the spine of a Cinemachines video, and the one track every scene needs.

Add a `Cinemachine Track` and bind it to *CMC_MainPicture*, the main Cinemachine brain, which the framework put under *CinemachinesRoot* → *CinemachinesBrains*. Onto that track go `Cinemachine Shot` clips, one per shot.

The quickest way to make one is to drag a Cinemachine camera from the hierarchy onto the track: the clip is created with that camera already assigned.

A clip added any other way arrives empty, and an empty clip is an empty shot: it names no camera, so there is nothing for the brain to cut to. Select it and put one of the scene's cameras into its **Virtual Camera** field in the inspector, which is also where the camera of an existing shot is changed for another.

That assignment is the entire content of a shot — where it begins, how long it lasts and what it gives way to are all decided by where the clip lies on the track.

Whichever clip is under the playhead, its camera is the live one.

> [!NOTE]
> A clip is labelled on the track with the name of the camera assigned to it, which is what the suffix typed into **Suffix for Object** before pressing **Add Camera** is worth. Where the camera's name is not what you want to read there, the clip's **Display Name** overrides it: the two shots in the picture above are called *Intro: Zoom-In* and *Focus on City* that way, though their cameras are not.

How two clips are laid out decides what happens between them:

* Butted end to end, the video **cuts** from one camera to the next.
* Overlapped, it **blends**, and the length of the overlap is the length of the blend. Drag one clip further over its neighbour to draw the blend out, and apart to shorten it.

That is the whole of it: a row of clips is a sequence of shots, and the gaps you leave or close between them are the edit. A camera may be used by as many clips as you like, so a shot can return to a viewpoint seen earlier.

## A second picture

The framework sets up a second brain, *CMC_PictureInPicture*. Give it a `Cinemachine Track` of its own and it is driven exactly as the first is, from its own clips and cameras.

The two brains render into two separate render textures, *CinemachinesMainOutput* and *CinemachinesPIPOutput*, so the second picture can be recorded on its own or inset into the first. See [Recording a scene with the Recorder package](CinemachinesExportRecorderClips).

## Firing signals

A signal track carries markers rather than clips. Add a `Signal Track`; what it binds to is a `Signal Receiver`, and the framework put one on the Cinemachines scene game object when the scene was created, so drag that object into the binding field.

To place a signal, right-click the track at the moment it is to fire — the marker lands where you click — and take one of two entries:

* **Add Signal Emitter** makes the marker with no signal chosen yet.
* **Add Signal Emitter From Signal Asset** asks which signal first, which is the shorter way round when the signal already exists.

Select the marker, and its inspector shows **Emit Signal**, naming the signal it emits: one of those made with **Add Signal**, or a new one through **Create Signal…**. Two options sit below it. **Retroactive** fires the signal even when playback starts past the marker, and **Emit Once** fires it only on the first pass of a looping timeline.

That same inspector tells you whether anything is listening. Where the bound receiver has no entry for this signal it says so plainly, and **Add Reaction** adds one there and then, without going to the receiver itself. The reaction is a method on any component of any object in the Unity scene, chosen as on any UnityEvent: drag the object in, then pick the method from the list.

Markers can be dragged along the track afterwards, so the timing of a cue is something you watch against the shot rather than a number you guess at in a script. See [Creating a signal](CinemachinesScene#creating-a-signal).

### An example: starting the evolution

The use that comes up first in SEE is setting a code city evolving at a chosen moment of the video.

A `SEECityEvolution` game object carries an `AnimationInteraction` component, which is what the buttons of the evolution player press. Its `PressPlay()` starts and pauses the evolution, and `PressReverse()`, `PressFastForward()` and `PressFastBackward()` sit beside it. All four take no argument, so all four appear in the reaction list.

A signal calling `PressPlay` therefore starts the city evolving on the frame you chose. The alternative is clicking the play button by hand while the recording runs, which is the thing the cue exists to avoid: the camera move and the evolution begin together, the same way on every take.

> [!NOTE]
> `AnimationInteraction` is put on the city object by **Start Evolution**, and not before. Until that has been pressed there is no such component for the reaction to point at, so start the evolution once before wiring the signal up.

> [!WARNING]
> A reaction aimed at a code city refers to an object outside the Cinemachines root, and those references do not survive a play-mode restore. After restoring a root, check that the reactions still name what they used to; see [Backing up and restoring](CinemachinesBackupRestore).

## Driving the rest of the scene

Cameras aside, two track types cover most of what a shot asks of the objects in *OtherObjects*:

* An `Activation Track` bound to a game object switches it on for the length of its clip and off again after — a light, a label, a prop wanted for one shot only. Right-click the track for **Add Activation Clip**, then drag the clip's ends to the moments the object is to come and go.
* An `Animation Track` bound to an `Animator` moves the object itself, for anything that has to move without being a camera. Its clips cannot be made from the menu: either drag an existing `AnimationClip` from the project onto the track, or press the record button in the track's header and move the object in the scene view, which keys it where the playhead stands.

## Keeping a long timeline readable

Tracks can be gathered into **track groups**, which fold away. One group per shot, as in the picture above, keeps a video of a dozen shots legible where the alternative is thirty tracks in a single column. The **+** menu that adds tracks offers **Track Group** as well; drag tracks onto the group to move them inside it, and use **Track Sub-Group** to nest a group within a group.

A track can also be silenced or frozen from its own context menu: **Mute** leaves it in place but stops it having any effect, which is how a shot is set aside without being deleted, and **Lock** protects it from being edited by accident while you work on its neighbours. Both have a *selected track only* variant for acting on one track of a selection.

## Watching it

Dragging the playhead moves the cameras at once, in the scene view, with the game stopped. Most of the work of timing a shot is done this way rather than by playing anything.

The preview controls at the top left of the window play the timeline in the editor when you want to see it run.

> [!WARNING]
> Changes made while the game is running are lost on leaving play mode. The framework backs the Cinemachines root up as you leave, so that they can be put back; see [Backing up and restoring](CinemachinesBackupRestore).

## Where the timeline lives

Each scene's timeline is an asset, *Timeline.playable*, in the folder that scene owns in the project. Deleting the scene deletes the folder and the timeline with it.

<!-- navigation -->

---

← [Creating and managing a Cinemachines scene](CinemachinesScene) | [Overview](CinemachinesIndex) | [Creating splines](CinemachinesCreateSpline) →
