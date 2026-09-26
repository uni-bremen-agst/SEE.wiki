# Integrating Recorder-Clip to Timeline

With the ```Recorder```-Extension, it's fairly trivial in terms of recording Video-Clips utilizing Cinemachines.
In order to record a video, there need some prerequisites fulfilled:

 * User is running inside the Unity-Editor, as this enables easier editing of the Environment and the Timeline(-s)
 * A Unity-Camera, which includes a Cinemachine-Brain
 * A Timeline, which is filled with Cinemachine-Cameras onto Cinemachine-Tracks

The Unity-Cameras responsible for the Cinemachines output their view into [RenderTextures](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/RenderTexture.html), with `CinemachinesMainOutput` being used for the Primary Framing and `CinemachinesPIPOutput` for the Picture-in-Picture Output.

For the Recorder to record those RenderTextures, the Timeline needs to have a `Recorder-Track` with atleast one `Recorder-Clip`.

The Clips should all apply at least these Settings, excluding ```Clip Timings```, to make sure, that they record from the Primary Output. 

![Preferred Settings for the Recorder Clip](./images/cinemachines/cinemachines_recorder_clip.jpg)

The User can set, where the File will be saved in under ```Output File``` → ```Path``` and ```File Name```.

> ![Note]  
> Using the Timeline for recording the Video will result the recording Client to slow-down.  
> This ensures that the recording is at a fixed frame rate, like 30 or 60 fps.  
> Recording as the Host might introduce syncing and networking issues.  