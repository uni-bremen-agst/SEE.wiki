# Positioning a camera procedurally

![The Cinemachine Camera component with its position options](./images/cinemachines/cinemachines_camera-component_position-menu.png)

**Position Control**, under **Procedural Components**, decides where the camera is at each moment. This is the same dropdown the previous page reached into: `Spline Dolly` is one of its entries, and choosing it is what puts a camera on a spline.

The other entries answer a different question. A spline settles the camera's route in advance, which is what a planned demonstration wants. The rest tie the camera to the **Tracking Target** and let it be led by whatever that object does — which is what you need when the thing being filmed is not something you have scripted: a player's avatar walking the city, another participant in a multi-user session, an object whose movement is driven from elsewhere. You cannot draw a spline for a route nobody has decided yet.

Where the camera *looks* is a separate choice, made under **Rotation Control** and described in [Camera rotation options](CinemachinesCameraRotation). The two are independent, so a camera may travel a spline of your drawing while holding an avatar in frame.

## Methods

### None

Procedural positioning is switched off and the camera stays where it is.

### Follow

The camera copies the position of the `Tracking Target` named in the `Cinemachine Camera` component, keeping a fixed offset from it.

See [the manual page](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineFollow.html) for details.

### Spline Dolly

The camera takes its position from a game object carrying a `Spline Container` component, and so travels a route fixed in advance. It can sit at one place on that route or be carried along it by the **Automatic Dolly** option.

This is the method the previous page is about. For assigning the spline, moving along it automatically and setting the pace, see [Moving cameras and objects along splines](CinemachinesSplineUsage); the [Cinemachine manual](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineSplineDolly.html) covers the component's remaining options.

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
