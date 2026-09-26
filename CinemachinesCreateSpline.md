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

The Splines package offers, under *GameObject* → *Spline*, a number of preset shapes that can be taken and reshaped for a Cinemachines scene. A free-form spline is drawn instead with the **Create Spline** tool, the last in the palette down the left-hand side of the scene view.

![The Create Spline tool, marked in red, in the tool palette of the scene view](./images/cinemachines/cinemachines_splinetool.jpg)

The tool is always offered. What it does depends on what is selected when you start clicking:

* With a game object carrying a `SplineContainer` selected, the knots go into that spline. This is the case you want: **Add Spline** makes such an object under the *Splines* group of your Cinemachines scene, so select that one and keep it selected. See [Creating and managing a Cinemachines scene](CinemachinesScene).
* With anything else selected, the tool makes a game object of its own, named *Spline*, at the root of the Unity scene rather than inside your Cinemachines scene. The spline works, but it is in the wrong place and has to be moved where it belongs by hand.

Knots — the individual points of a spline — are placed on whatever surface you click, a wall or a floor say; clicking into empty space places them where the cardinal planes intersect. They form the path in the order you place them. Clicking the first knot again closes the spline into a loop, and <kbd>Esc</kbd> leaves the tool when the spline is finished.

Selecting a spline game object also brings up the *spline context* in the same toolbar, which is where the knots of a finished spline are moved, rotated and scaled. Those tools, unlike **Create Spline**, appear only while such an object is selected.

<!-- navigation -->

---

← [Using the Timeline window](CinemachinesTimeline) | [Overview](CinemachinesIndex) | [Configuring and using splines](CinemachinesSplineUsage) →
