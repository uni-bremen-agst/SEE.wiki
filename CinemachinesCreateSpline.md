# Creating and modifying a spline

The Splines package offers, under *GameObject* → *Spline*, a number of preset shapes that can be used and reshaped for a Cinemachines scene. A free-form spline takes a few steps more.

![Inactive Spline-Tool in Unity-Scene](./images/cinemachines/cinemachines_splinetool_inactive.jpg)
![Active Spline-Tool in Unity-Scene](./images/cinemachines/cinemachines_splinetool_active.jpg)

The spline tool, which is always available, draws a spline directly into the scene. Its knots — the individual points of a spline — are placed on whatever surface you click, a wall or a floor say; clicking into empty space places them where the cardinal planes intersect. Press <kbd>Esc</kbd> to leave the tool when the spline is finished.

![Preview of Scene-View, with Spline-Context active and Spline-Tool available](./images/cinemachines/cinemachines_scene_draw_spline_tool.jpg)

A spline meant for a Cinemachines scene needs a game object carrying a *SplineContainer* component, which the *CinemachinesScene* component creates for you; see [Creating and managing a Cinemachines scene](CinemachinesScene).

Splines let a camera, or any other object, move along a path fixed in advance. For that to work, the scene must hold a properly defined spline.

Select the spline game object you created, and make sure it stays selected for the steps below.

The *SplineContainer* component lets you define points in space. They form a path in the order you create them.

To edit the selected container you must be in the *spline context*, which appears in the toolbar at the top left of the scene view. It is offered only while a game object with a *SplineContainer* component is selected.

![Unity Editor in Spline Context](./images/cinemachines/cinemachines_insplinecontext.png)

With the spline game object selected and the **Create Spline** tool chosen from that toolbar, click in the scene to place knots, and they form the spline. Clicking the first knot again closes the spline into a loop.

![Unity Editor in both Spline Context, with the "Create Spline"-Tool selected](./images/cinemachines/cinemachines_insplinecontext_edit.png)

A spline can also be drawn straight from the scene view: choose **Create Spline** at the top left of the viewport and click where the camera or object is to travel.

> [!NOTE]
> A spline created that way appears as a game object named *Spline* at the root of the Unity scene, not inside the Cinemachines scene, so you will have to move it there yourself.

<!-- navigation -->

---

← [Using the Timeline window](CinemachinesTimeline) | [Overview](CinemachinesIndex) | [Configuring and using splines](CinemachinesSplineUsage) →
