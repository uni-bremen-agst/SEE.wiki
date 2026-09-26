# Setting-Up Unity Scene for Cinemachine Use

The Cinemachine's Extension for the Unity-Engine enables Game and Filmmakers to create and manage Cutscenes, Animations and automated Camera Movements for a Unity-Project.
In order to use and record Video-Clips inside a Unity-Scene, the Scene needs to contain specific GameObjects to enable the ability to create and manage Cinemachine Elements and Scenes.

In order to easily utilize and manage Cinemachine-Elements like Splines, Timelines, Signals and other Elements, utilize one of the following methods:
 * Create GameObject and add the ```Cinemachines Root```-Component manually.
 * Select on the top menu-bar the *GameObject* → *SEE* → *Cinemachines* → *Create Cinemachines Root* option.
 * Select on the top menu-bar under *SEE* → *Cinemachines* the *Create Cinemachines Root* option.

![Preferred way of creating a Cinemachines-Root](./images/cinemachines/cinemachines_root_creation2.jpg)

This might freeze the Editor for a short moment, in order to update the Asset-Database.

![Inspector View of Cinemachines-Root](./images/cinemachines/cinemachines_root.png)

Every Component and GameObject, that are created for the sole purpose of using with the ```Cinemachine```-Extension, should be clearly labeled in order to minimize chances of confusing a Camera responsible for the Player-Viewport for a Camera, which is used for Cinemachines.

> [!Note]  
> Only one GameObject with a Cinemachines-Root Component can be active at a time.  
> Creation of new Cinemachines-Roots will cause the newly created Root to be inactive.  
