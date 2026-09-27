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

### Speed Profile

`Fixed Speed` travels the whole route at one pace. Where that is wrong — a fly-through that should crawl past what is worth seeing and get the approach over with — `Speed Profile` divides the spline into sectors and gives each a speed of its own. One camera and one spline still, with the pace written down rather than assembled afterwards out of several shots.

This one is ours rather than Cinemachine's; its source is `Assets/SEE/Cinemachines/Dolly/SpeedProfile.cs`.

**Speed List** holds the sectors, each of them two numbers:

* **Sector Start** — where the sector begins, as a fraction of the spline: 0 is the start and 1 the end. A fraction rather than a distance, so that redrawing the route does not shift the sectors off the places they were meant for.
* **Sector Speed** — the speed travelled while that sector is in force, in the same units as `Fixed Speed` above and so governed by the same `Spline Position` setting.

The sector in force is the last one to have begun. The order they are listed in makes no difference, but one of them must begin at 0: a position before every sector belongs to none of them, and there is then no speed to travel at.

**Easing** is the stretch, again as a fraction of the spline, over which a sector works up to its speed from the speed of the one before it. At 0 the speed changes from one frame to the next, which on film reads as a jolt rather than as a change of pace. The run-up begins at the boundary and is cut short where the next sector begins, so a sector shorter than the easing still arrives at its speed by its own end. The first sector has nothing to ease away from and begins at its own.

A slow look at the city between two brisker stretches, with `Spline Position` set to `Distance`:

| Sector Start | Sector Speed |
| --- | --- |
| 0 | 20 |
| 0.3 | 4 |
| 0.7 | 20 |

With **Easing** at 0.05 the camera slows into the city over the twentieth of the route before it, holds that pace across the middle, and gathers speed again after.

> [!NOTE]
> Where the profile cannot be followed the camera stays where it is, rather than travelling at some speed you did not ask for, and the console says why: an empty speed list, no sector at or before the current position, a sector whose speed is zero or less, or a dolly with no spline. Each is reported once rather than once a frame.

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

[Speed Profile](#speed-profile) above is an example, and its source is the shortest way to see what the four amount to in practice.

## When a spline is not the answer

Everything on this page hangs on one choice: `Spline Dolly`, under **Procedural Components** → **Position Control**. It is one entry of several, and it suits a shot whose route you settle yourself, which is most of a planned demonstration.

It cannot help where the camera has to follow something whose movement is not yours to decide — a player's avatar walking the city, or anything else driven from outside the timeline. There is no route to draw. The other entries of that dropdown tie the camera to a target instead, and are described in [Camera position options](CinemachinesCameraPosition), which comes next.

<!-- navigation -->

---

← [Creating splines](CinemachinesCreateSpline) | [Overview](CinemachinesIndex) | [Camera position options](CinemachinesCameraPosition) →
