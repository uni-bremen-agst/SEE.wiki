# Creating and Modifying a Spline

The Splines-Extension provides, over the Menu *GameObject* → *Spline*, multiple preset shapes that can be used and modified for usage in a Cinemachines-Scene.
However, to create a 'Free-Form' Spline, some steps need to be taken before creating a Spline.

![Inactive Spline-Tool in Unity-Scene](./images/cinemachines/cinemachines_splinetool_inactive.jpg)
![Active Spline-Tool in Unity-Scene](./images/cinemachines/cinemachines_splinetool_active.jpg)

The Spline-Tool, which is always available, can be used to directly draw a Spline into the Unity-Scene.
The Knots, the individual Points on a Spline, will be placed on an applicable Surface, if the user clicks on a Surface, like a Wall or Floor, or the intersection point of the cardinal-planes, when the user clicks into the void.
Once the user determines, that the spline is complete, the Tool can be exited by pressing the Escape-Key on the Keyboard.

![Preview of Scene-View, with Spline-Context active and Spline-Tool available](./images/cinemachines/cinemachines_scene_draw_spline_tool.jpg)

If the Spline is being created for use inside a Cinemachines-Scene, then a GameObject with a Spline-Container Component need to be created, utilizing the Cinemachines-Scene Component (refer [Creating and Managing a Cinemachines-Scene](CinemachinesScene) for creating such Object).

Using Splines inside a Unity-Scene for Cinemachines enables a Camera and other Objects to move along a pre-defined Path inside a Unity-Scene.
In order to have these Objects move along said Pathing, there needs to be a validly defined Spline Object inside the Scene.

To create a Spline for a Cinemachines-Scene, make sure you have your created Spline-GameObject selected.

With the *Spline Container*-Component you are able to define multiple Points in 3D-Space, which will create a linear Pathing from these Points, based on order in which these Points where created.

In order to easily manipulate the selected *Spline Container*, the current Editor Context needs to be in *Spline Context*, found in the top-left Toolbar in the Scenes-Viewport, which is only available, when a GameObject with a *SplineContainer*-Component is selected.

![Unity Editor in Spline Context](./images/cinemachines/cinemachines_insplinecontext.png)

Utilizing the Editor-Tool *Create Spline* on the top-left toolbar inside the Scene-Viewport, while the newly created Spline GameObject is selected, lets you click in the Scene and place Knots, which will form the Spline.  
Clicking in the first Knot will close the Spline and create a loop.

![Unity Editor in both Spline Context, with the "Create Spline"-Tool selected](./images/cinemachines/cinemachines_insplinecontext_edit.png)

Alternativly, you can utilize the Unity-Editors Scene-View to create a Spline.
For that select the *Create Spline*-Option on the topleft of the Scene-Viewport and click on the Positions, where you want to move your Cameras or Object on.

> [!Note]  
> Creating a Spline that way will result in the creation of a GameObject named *Spline* on the Root of the Unity-Scene  
