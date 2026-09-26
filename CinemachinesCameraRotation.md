# Procedural Rotation of the Camera

![Cinemachine Camera with Options for Rotation](./images/cinemachines/cinemachines_camera-component_rotation-menu.png)

For some Shots, the Director might want to keep a specify Object or Object-Group, further referred to as ```the Target```, in focus or have it rotate a specific way.
In order to manipulate the Rotation of the Cinemachine-Camera, adjust the ```Rotation Control```-Property inside the ```Cinemachine Camera```-Component.

For most Shots, using either the ```Rotation Composer``` or the ```Hard Look At``` Options, while also defining the ```Tracking Target``` or the ```Look At Target``` with an GameObject, that the Camera should track and keep in Frame.

## Selecting a Method for Camera Following an Object
```Cinemachines``` provides multiple Methods of how a ```Cinemachine Camera``` can keep ```the Target``` in focus.

### None
This disables the procedural rotation for this Camera, making it stay still in the Scene.

### Rotate with follow Target
With this Option, the ```Cinemachine Camera``` copies the rotation of the Object defined by the ```Tracking```-Property in the Component.

Follow the [Unity-Documentation on this Option](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineRotateWithFollowTarget.html) for more Details.

### Spline Dolly LookAt Targets

The ```Spline Dolly LookAt Targets``` Option enables the possibility for the Cinemachine Camera to re-select and rotate the Camera to a new Point, based on what Indexing Method is used, like normalized Distance or which Knot the Camera is currently closest to.

This minimizes the need to manually select Target with Signals on the Scenes Timeline and for smoother transitions.

More details can be found on the [Official Documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineSplineDollyLookAtTargets.html)

### Rotation Composer
The ```Rotation Composer```-Setting and -Component gives the Director control over how ```the Target``` is being kept in Frame.
Through the ```Rotation Composer```, the Director can define a damping Effect, which determines how smooth or heavy the rotation of the Camera is.

Additionally, the Camera can be setup to '*look ahead*' to ```the Target``` with the ```Lockahead Time```-, ```Lookahead Smoothing```- and ```Lookahead Ignore Y```-Properties.

Some of these Settings can be modified and visualized within the ```Game View``` and through the ```Scene Handles```.

For more Information, follow the [Official Documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineRotationComposer.html) for this Method.

### Hard Look At
This Setting is self-explanatory.
It makes sure, that the ```Look At```-Object, defined in the ```Cinemachine Camera```-Component, is always in the Center of the Frame.

An Offset can be applied, via the ```Look At Offset```-Property, which offsets the Point in 3D-Space, which the camera focuses, while still following the defined ```Look At```-Object.

More Details can be found in the [Official Documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineHardLookAt.html) for the ```Hard Look At```-Option

### Pan Tilt
The ```Pan Tilt```-Option strictly doesn't follow any Object, but its rotation can be controlled with external means, like with user Input.

For more Details, follow the [Documentation on this Option](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachinePanTilt.html)
