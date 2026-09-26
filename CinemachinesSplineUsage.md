# Moving cameras and objects along splines

The Cinemachine and Splines packages let Cinemachine cameras, and other game objects, travel along a spline. On how to make one, see [Creating and modifying a spline](CinemachinesCreateSpline).

Several objects may share one spline, since objects moving along a spline should not collide.

## Assigning a spline to a Cinemachine camera

![Options for procedural positioning in the Cinemachine Camera](./images/cinemachines/cinemachines_camera-component_position-menu.png)

Once a spline exists, set up a `Cinemachine Camera` to follow it. In the `Cinemachine Camera` component, choose `Spline Dolly` under **Procedural Components** → **Position Control**. The component this needs is added for you.

![Options of the Cinemachine Spline Dolly component](./images/cinemachines/cinemachine_camera-component_pathing.png)

In the `Cinemachine Spline Dolly` component, name the spline to follow under its `Spline` property.

The camera can then either be moved along the spline automatically, through the `Automatic Dolly` property, or held at a fixed position.

An offset can be applied to the camera as well, for cases where the spline itself should stay where it is.

## Assigning a spline to other objects

Moving something other than a Cinemachine camera takes one step more. The game object, or group of them, that is to travel along the spline — *the subject* below — must carry a `Cinemachine Spline Cart` component, which gives it the options a Cinemachine camera has when it follows a spline.

`Cinemachine Spline Cart` behaves as `Cinemachine Spline Dolly` does for cameras; it is the more general of the two.

Having added it, set the spline the subject is to follow under the `Spline` property. The subject can then be moved automatically through `Automatic Dolly`, or held at a fixed position, exactly as a camera can.

## Automatic dolly methods

A `Cinemachine Spline Dolly` or `Cinemachine Spline Cart` can either stay at a fixed position or have its position updated by an automatic dolly method, chosen in the property of that name.

Several methods are available, some shipped with the package and some written for SEE.

### None

The position is not altered at all. Use this where something else updates it, a script of your own for instance.

### Fixed Speed

The position advances at a constant speed, which is set in the `Speed` property and can be changed either while editing or at runtime from a script.

There is no one unit for it. Cinemachine defines the property as a speed "in current position units per second", and those are the units chosen beside `Spline Position` on the same component. The same number therefore means three different things:

* With `Distance`, it is Unity world units per second. `Speed` 2 covers two units of spline each second, whatever the spline's length.
* With `Normalized`, it is whole splines per second. `Speed` 1 travels the entire spline in one second and `Speed` 0.1 takes ten, whatever its length.
* With `Knot`, it is knot indices per second. `Speed` 1 passes one knot per second, so the pace over the ground rises and falls with the spacing of the knots.

`Distance` is usually the one to want. It is the only one of the three in which the camera's speed through the city does not depend on how the spline happened to be drawn: lengthening a route in `Normalized` makes the camera faster, and adding a knot in `Knot` makes it slower, where in `Distance` neither changes anything.

### Nearest Point to Target

Where the camera or object is to follow its view target closely, set the method to `Nearest Point to Target`. The target is the one named by the `Tracking Target` property of the `Cinemachine Camera` component.

This method looks for the point on the spline nearest that target.

`Search Resolution` governs how accurate the result is by dividing the spline into that many segments; the default is 4. Raising it improves accuracy at the cost of more computation.

`Search Iteration` governs how often those segments are subdivided again before the position is settled; the default is 2. Here too, more iterations mean more accuracy and more computation.

## Writing your own method: the ISplineAutoDolly interface

A method of your own is written by implementing the *ISplineAutoDolly* interface. For it to be offered in the editor, all of the following must be implemented:

* `bool SplineAutoDolly.ISplineAutoDolly.RequiresTrackingTarget;`
* `float SplineAutoDolly.ISplineAutoDolly.GetSplinePosition(MonoBehaviour sender, Transform target, SplineContainer spline, float currentPosition, PathIndexUnit positionUnit, float deltaTime);`
* `void SplineAutoDolly.ISplineAutoDolly.Reset();`
* `void SplineAutoDolly.ISplineAutoDolly.Validate();`

*SimpleSpeedController*, in `Assets/SEE/Cinemachines/Dolly/SimpleSpeedController.cs`, is an example.

<!-- navigation -->

---

← [Creating splines](CinemachinesCreateSpline) | [Overview](CinemachinesIndex) | [Camera position options](CinemachinesCameraPosition) →
