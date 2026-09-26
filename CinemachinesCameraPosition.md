# Positioning a camera procedurally

![The Cinemachine Camera component with its position options](./images/cinemachines/cinemachines_camera-component_position-menu.png)

**Position Control**, under **Procedural Components**, positions the camera at runtime according to some condition, usually its relation to the **Tracking Target** or to another object.

Cinemachine offers several methods, each for a different purpose.

## Methods

### None

Procedural positioning is switched off and the camera stays where it is.

### Follow

The camera copies the position of the `Tracking Target` named in the `Cinemachine Camera` component, keeping a fixed offset from it.

See [the manual page](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineFollow.html) for details.

### Spline Dolly

The camera takes its position from a game object carrying a `Spline Container` component with a spline defined in it, and so moves along a fixed path. It can sit at one place on that path or be moved along it by the **Automatic Dolly** option.

See the [Cinemachine manual](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineSplineDolly.html), or [Moving cameras and objects along splines](CinemachinesSplineUsage) in this wiki.

### Hard Lock to Target

[Hard Lock to Target](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineHardLockToTarget.html) copies the position of the `Tracking Target` named in the `Cinemachine Camera` component and gives it to the camera unchanged.

**Damping** delays how quickly the camera answers a movement of the target, in seconds.

### Third Person Follow

[Third Person Follow](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineThirdPersonFollow.html) holds the camera in place relative to the **Tracking Target**. With the further options of the component it can be set up to look over the target's shoulder.

### Orbital Follow

The camera may rotate about the **Tracking Target** at a varying distance. Adding a `Cinemachine Input Axis Controller` to the camera puts that movement under the user's control.

See the manual page on [Orbital Follow](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineOrbitalFollow.html).

### Position Composer

The camera is moved so as to keep the **Tracking Target** at a chosen place on the screen.

See the manual page on the [Position Composer](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachinePositionComposer.html).

<!-- navigation -->

---

← [Configuring and using splines](CinemachinesSplineUsage) | [Overview](CinemachinesIndex) | [Camera rotation options](CinemachinesCameraRotation) →
