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

The Splines package offers, under *GameObject* → *Spline*, a number of preset shapes that can be taken and reshaped for a Cinemachines scene. A free-form spline is drawn instead, with the **Create Spline** tool and the tool context set to *Spline*.

![The Unity editor drawing a spline of a Cinemachines scene, with the tool context and the Create Spline tool marked in the Tools overlay](./images/cinemachines/cinemachines_splinetool.jpg)

Both live in the **Tools overlay**, the narrow column of buttons floating over the left of the scene view. Its last button is **Create Spline**; its first is the **tool context**, and that one decides what the tool does:

* In the *Spline* context — the button shows a spline curve, as in the picture — clicking in the scene adds knots to the spline you have selected.
* In the *GameObject* context, where the button shows a cube, the selection is ignored. Every drawing makes a game object of its own, named *Spline*, at the root of the Unity scene, and the spline you meant to extend is left exactly as it was.

The ordinary way round asks nothing of you: **Add Spline** switches the context to *Spline* and picks up the drawing tool itself, so after pressing it you can click straight into the scene and the knots go into the spline just made.

To go back to a spline made earlier, select it under the *Splines* group of your Cinemachines scene and press **Create Spline**. The context is usually still *Spline* from before, and then that is all it takes. See [Creating and managing a Cinemachines scene](CinemachinesScene).

> [!IMPORTANT]
> If drawing produces a new *Spline* at the top of the hierarchy while the spline you selected stays unchanged, the context has gone back to *GameObject*. Switch it with the first button of the overlay and draw again. The strays can be deleted; nothing in your Cinemachines scene refers to them.

Knots — the individual points of a spline — are placed on whatever surface you click, a wall or a floor say; clicking into empty space places them where the cardinal planes intersect. They form the path in the order you place them. Clicking the first knot again closes the spline into a loop, and <kbd>Esc</kbd> leaves the tool when the spline is finished.

The *Spline* context also carries the tools for moving, rotating and scaling the knots of a finished spline. Those, unlike **Create Spline**, exist only inside it.

<!-- navigation -->

---

← [Using the Timeline window](CinemachinesTimeline) | [Overview](CinemachinesIndex) | [Configuring and using splines](CinemachinesSplineUsage) →
