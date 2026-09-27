# Rotating a camera procedurally

![The Cinemachine Camera component with its rotation options](./images/cinemachines/cinemachines_camera-component_rotation-menu.png)

For some shots the director wants a particular object, or group of them — *the target* below — kept in view, or wants the camera to turn in a particular way. The `Rotation Control` property of the `Cinemachine Camera` component governs this.

Most shots are served by either `Rotation Composer` or `Hard Look At`, together with a `Tracking Target` or `Look At Target` naming the object to be kept in frame.

Where no object in the scene is the right thing to name — the gap between two buildings, say, or a point that drifts as the shot proceeds — name a focus object instead. See [Creating a focus object](CinemachinesScene#creating-a-focus-object).

## Methods

Cinemachine offers several ways for a camera to keep the target in view.

### None

Procedural rotation is switched off and the camera stays as it is.

Use it when the framing is settled by hand and must not drift: a held establishing shot of the whole city, or the last frame of a sequence. It is also the setting to choose when the camera's rotation is keyed on an `Animation Track` of the timeline, since a procedural method and the animation would otherwise be writing to the same transform at once.

### Rotate with Follow Target

The camera copies the rotation of the object named by the `Tracking Target` property.

Use it when the shot should face whichever way something else is facing. Filming a player's avatar from behind, the camera turns as the avatar turns, so the viewer is shown the street the avatar has decided to walk down rather than the one you guessed at.

See the [Unity documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineRotateWithFollowTarget.html) for details.

### Spline Dolly LookAt Targets

The camera turns towards a new point as it travels, choosing that point by the indexing method in use, such as normalized distance along the spline or the knot the camera is nearest to.

This spares you selecting targets by hand with signals on the timeline, and gives smoother transitions.

Use it for a tour. One flight past several landmarks — the package under review, then the class that depends on it, then the test that covers them both — with the camera turning to each in its turn. The targets are attached to points on the spline itself, so the shot is adjusted by dragging them along the route rather than by cueing signals on the timeline.

> [!NOTE]
> This method takes its spline from the `Cinemachine Spline Dolly` beside it, so it works only where **Position Control** is set to `Spline Dolly`. It is the one rotation method tied to a particular choice of position.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineSplineDollyLookAtTargets.html).

### Rotation Composer

`Rotation Composer` gives the director control over how the object named by `Look At` is kept in frame, including a damping effect that settles how smoothly or how heavily the camera turns.

The camera can also be made to look ahead of the target, through the `Lookahead Time`, `Lookahead Smoothing` and `Lookahead Ignore Y` properties.

Some of these settings can be adjusted and seen directly in the **Game** view and through the scene handles.

Use it when the subject moves and the shot should look filmed rather than mechanical: following an avatar across the city, held a little off centre with room ahead of it, the damping absorbing the jitter of its steps. It is also what to reach for when a part of the city is changing — a building growing over an evolution — and should stay in frame without the camera snapping to every alteration.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineRotationComposer.html).

### Hard Look At

The object named by `Look At` in the `Cinemachine Camera` component is always held at the center of the frame.

`Look At Offset` shifts the point in space the camera looks at, while it goes on following that same object.

Use it for a hero shot of one thing, where the subject belongs in the middle of the frame and is to stay there exactly: a camera circling a single building while it holds the centre, or a spline flight past a focus object marking the gap between two of them. Where `Rotation Composer` gives a shot that breathes, this one gives a shot that does not, which is the point when the subject is the whole of the picture.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineHardLookAt.html).

### Pan Tilt

`Pan Tilt` follows no object at all. Its rotation is driven from outside, by user input for instance.

Use it where the camera is steered rather than directed: a view the presenter turns by hand during a live demonstration, or one wired to a `Cinemachine Input Axis Controller` in the running application. It is the method least suited to a recorded video, a recording wanting the same result on every take.

See the [documentation](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachinePanTilt.html).

<!-- navigation -->

---

← [Camera position options](CinemachinesCameraPosition) | [Overview](CinemachinesIndex) | [Recording a scene with the Recorder package](CinemachinesExportRecorderClips) →
