# Procedural Positioning of Cameras

![Cinemachine Camera with Options for Position](./images/cinemachines/cinemachines_camera-component_position-menu.png)

The Position Control under the Procedural Components allows for positioning of the Camera during Runtime, based on conditions, mostly aligning with the **Tracking Target** or a different Object.

There are multiple Options available from the Cinemachine-Extension, with each having a different purpose.

## Methods for Positioning

### None
This Option disables procedural positioning, thus making the camera stay still in the Scene.

### Follow
This Method and Component copies the Position of the ```Tracking Target``` set by the ```Cinemachine Camera```, while also maintaining an Offset. 

For a detailed explanation, read [its Manual Page](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineFollow.html) for more information.

### Spline Dolly
The Spline Dolly gets its Position for an assigned GameObject, that contain a ```Spline Container```-Component with a defined Spline.
This allows the Camera to move along a fixed Path, being positioned statically or dynamically with the **Automatic Dolly**-Option.

More Information about this Method can be read in the [Cinemachine Manual about this Option](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineSplineDolly.html) or in the [Chapter about using the Spline](./CinemachinesSplineUsage.md) inside this Wiki.
### Hard Lock to Target
The [Hard Lock to Target](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineHardLockToTarget.html)-Option simply copies the Position of the ```Tracking Target```, defined inside ```Cinemachine Camera``` Component, and applies it to the Camera.

The **Damping**-Field applies a delay to the responsiveness to the Camera, measured in Seconds.

### Third Person Follow
The [Third Person Follow](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineThirdPersonFollow.html)-Option allows for a Camera to be kept in Place relative to the **Tracking Target**.  
The Camera can be Set-Up to watch ''over the Shoulder'' of the **Tracking Target**, with the additional Options inside the Component.

### Orbital Follow
This Option allows for Rotation in a variable relationship to the **Tracking Target**.
Including a ```Cinemachine Input Axis Controller``` to the Camera enables the control of the position of the camera.

For more Information, read the [Manual Page about the Orbital Follow](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineOrbitalFollow.html)-Option inside the Cinemachine Manual.

### Position Composer
The Position Composer moves the Camera to ensure a desired Screen-Space Position relative to the **Tracking Target**.

The [Manual Page about the Position Composer](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachinePositionComposer.html) includes more Information about this Option and the associated Component.