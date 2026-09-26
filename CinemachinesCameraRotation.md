# Rotating a camera procedurally

![The Cinemachine Camera component with its rotation options](./images/cinemachines/cinemachines_camera-component_rotation-menu.png)

For some shots the director wants a particular object, or group of them — *the target* below — kept in view, or wants the camera to turn in a particular way. The `Rotation Control` property of the `Cinemachine Camera` component governs this.

Most shots are served by either `Rotation Composer` or `Hard Look At`, together with a `Tracking Target` or `Look At Target` naming the object to be kept in frame.

Where no object in the scene is the right thing to name — the gap between two buildings, say, or a point that drifts as the shot proceeds — name a focus object instead. See [Creating a focus object](CinemachinesScene#creating-a-focus-object).

## Methods

Cinemachine offers several ways for a camera to keep the target in view.

### None

Procedural rotation is switched off and the camera stays as it is.

### Rotate with Follow Target

The camera copies the rotation of the object named by the `Tracking Target` property.

See the [Unity documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineRotateWithFollowTarget.html) for details.

### Spline Dolly LookAt Targets

The camera turns towards a new point as it travels, choosing that point by the indexing method in use, such as normalized distance along the spline or the knot the camera is nearest to.

This spares you selecting targets by hand with signals on the timeline, and gives smoother transitions.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineSplineDollyLookAtTargets.html).

### Rotation Composer

`Rotation Composer` gives the director control over how the target is kept in frame, including a damping effect that settles how smoothly or how heavily the camera turns.

The camera can also be made to look ahead of the target, through the `Lookahead Time`, `Lookahead Smoothing` and `Lookahead Ignore Y` properties.

Some of these settings can be adjusted and seen directly in the **Game** view and through the scene handles.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineRotationComposer.html).

### Hard Look At

The object named by `Look At` in the `Cinemachine Camera` component is always held at the center of the frame.

`Look At Offset` shifts the point in space the camera looks at, while it goes on following that same object.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineHardLookAt.html).

### Pan Tilt

`Pan Tilt` follows no object at all. Its rotation is driven from outside, by user input for instance.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachinePanTilt.html).

<!-- navigation -->

---

← [Camera position options](CinemachinesCameraPosition) | [Overview](CinemachinesIndex) | [Recording a scene with the Recorder package](CinemachinesExportRecorderClips) →
