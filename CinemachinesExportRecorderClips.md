# Adding a Recorder clip to a timeline

The Recorder package makes recording video clips from Cinemachine straightforward. A few things must be in place first:

 * You are running inside the Unity editor, which makes editing the environment and the timelines easier.
 * A Unity camera carrying a Cinemachine brain exists.
 * A timeline exists whose Cinemachine tracks are filled with Cinemachine cameras.

The Unity cameras behind Cinemachines render into [render textures](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/RenderTexture.html): `CinemachinesMainOutput` holds the primary framing and `CinemachinesPIPOutput` the picture-in-picture output.

For the Recorder to capture those textures, the timeline needs a `Recorder Track` holding at least one `Recorder Clip`.

Every clip should carry at least the settings below, `Clip Timings` aside, so that it records from the primary output.

![Preferred Settings for the Recorder Clip](./images/cinemachines/cinemachines_recorder_clip.jpg)

Where the file is written is set under `Output File` → `Path` and `File Name`.

> [!NOTE]
> Recording from the timeline slows the recording client down. That is deliberate: it keeps the recording at a fixed frame rate, 30 or 60 fps say.
> Recording as the host may bring synchronization and networking trouble with it.

<!-- navigation -->

---

← [Camera rotation options](CinemachinesCameraRotation) | [Overview](CinemachinesIndex) | [Backing up and restoring](CinemachinesBackupRestore) →
