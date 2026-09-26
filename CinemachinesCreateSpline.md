# Creating and modifying a spline

## What a spline is for

A spline is the route a camera travels through the city.

Without one, a moving shot has to be described moment by moment: the camera is here at this second and there at that one, and every change of mind means moving the key frames again. A spline turns that around. You draw the route once — along a street, around a building, up and away from the roofs — and then say separately how fast to travel along it. Where the camera is at any instant follows from the two.

That separation of *where* from *when* is the point of the thing, and it is what makes a shot worth revising:

* The route stays as it is while you change the speed, so a fly-through that feels hurried is slowed without being drawn again.
* The camera can look wherever you like while it travels the route; what it points at is not tied to which way it is going. A camera may run down a street while holding its gaze on one building.
* Several objects can share one spline, since nothing on a spline collides with anything else.

Splines are not only for cameras. Anything can be made to ride one — see [Moving cameras and objects along splines](CinemachinesSplineUsage).

## Drawing a spline

The Splines package offers, under *GameObject* → *Spline*, a number of preset shapes that can be used and reshaped for a Cinemachines scene. A free-form spline takes a few steps more.

The spline tool, which is always available, is the last of the tools in the palette down the left-hand side of the scene view (it is available only if you select a game object holding a `SplineContainer`; such game objects are created under your Cinemachines scene's `Splines` game objects as created when you pressed button **Add Spline**):

![The spline tool, marked in red, at the foot of the tool palette of the scene view](./images/cinemachines/cinemachines_splinetool.jpg)

It draws a spline directly into the scene. Its knots — the individual points of a spline — are placed on whatever surface you click, a wall or a floor say; clicking into empty space places them where the cardinal planes intersect. Press <kbd>Esc</kbd> to leave the tool when the spline is finished.

A spline meant for a Cinemachines scene needs a game object carrying a *SplineContainer* component, which the *CinemachinesScene* component creates for you; see [Creating and managing a Cinemachines scene](CinemachinesScene).

Splines let a camera, or any other object, move along a path fixed in advance. For that to work, the scene must hold a properly defined spline.

Select the spline game object you created, and make sure it stays selected for the steps below.

The *SplineContainer* component lets you define points in space. They form a path in the order you create them.

To edit the selected container you must be in the *spline context*, which appears in the toolbar at the top left of the scene view. It is offered only while a game object with a *SplineContainer* component is selected.

![The spline context in the scene view toolbar](./images/cinemachines/cinemachines_insplinecontext.png)

With the spline game object selected and the **Create Spline** tool chosen from that toolbar, click in the scene to place knots, and they form the spline. Clicking the first knot again closes the spline into a loop.

![The spline context with the Create Spline tool selected](./images/cinemachines/cinemachines_insplinecontext_edit.png)

A spline can also be drawn straight from the scene view: choose **Create Spline** at the top left of the viewport and click where the camera or object is to travel.

> [!NOTE]
> A spline created that way appears as a game object named *Spline* at the root of the Unity scene, not inside the Cinemachines scene, so you will have to move it there yourself.

<!-- navigation -->

---

← [Using the Timeline window](CinemachinesTimeline) | [Overview](CinemachinesIndex) | [Configuring and using splines](CinemachinesSplineUsage) →
