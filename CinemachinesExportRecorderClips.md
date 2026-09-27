# Adding a Recorder clip to a timeline

The Recorder package makes recording video clips from Cinemachine straightforward. A few things must be in place first:

 * You are running inside the Unity editor, which makes editing the environment and the timelines easier.
 * A Unity camera carrying a Cinemachine brain exists.
 * A timeline exists whose Cinemachine tracks are filled with Cinemachine cameras.

The Unity cameras behind Cinemachines render into [render textures](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/RenderTexture.html): `CinemachinesMainOutput` holds the primary framing and `CinemachinesPIPOutput` the picture-in-picture output.

For the Recorder to capture those textures, the timeline needs a `Recorder Track` holding at least one `Recorder Clip`.

Every clip should carry at least the settings below, `Clip Timings` aside, so that it records from the primary output.

![Preferred settings for a Recorder clip](./images/cinemachines/cinemachines_recorder_clip.jpg)

## Recording

Setting the clip up is not recording. The Recorder writes while the game is running, so the video comes out of a play-mode session:

1. Open *Assets/Scenes/SEEStart.unity*. SEE is started from that scene, not from the scene being filmed.
2. Enter play mode. SEE loads, the timeline plays, and the Recorder captures the render texture over the span of its clip.
3. Leave play mode once the timeline has run out.

The file is written as play mode ends. That is also the moment the framework saves the Cinemachines root, so the dialog which then appears is expected rather than a sign that something went wrong: anything you adjusted while the recording ran can be put back from it. See [Backing up and restoring](CinemachinesBackupRestore).

> [!NOTE]
> Recording from the timeline slows the recording client down. That is deliberate: it keeps the recording at a fixed frame rate, 30 or 60 fps say.
> Recording as the host may bring synchronization and networking trouble with it.

## Where the file lands

Both halves of the name are set under **Output File**, and the picture above shows them.

**Path** is a place: the dropdown chooses what the path is relative to — *Project* being the project folder — and the box beside it names a folder below that, here `Recordings`. **File Name** is the name itself, and may carry wildcards; `<Recorder>_<Take>` names the file after the recorder and the take.

There is no need to work the result out. The absolute path is spelled out beneath the two as it will be written, with a button beside it that opens the folder. In the picture that is `<project>/Recordings/RecorderClip_002.mp4`.

**Take Number** counts up of its own accord, so a second recording lands beside the first instead of over it.

<!-- navigation -->

---

← [Camera rotation options](CinemachinesCameraRotation) | [Overview](CinemachinesIndex) | [Backing up and restoring](CinemachinesBackupRestore) →
