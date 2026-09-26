# Setting up a Unity scene for Cinemachine

Unity's Cinemachine package lets game makers and filmmakers create and manage cutscenes, animations and automated camera movements. To record video clips in a Unity scene, the scene must hold certain game objects, which is what our framework creates for you.

To set them up, use any one of the following:

 * Create a game object and add the `Cinemachines Root` component to it by hand.
 * Choose *GameObject* → *SEE* → *Cinemachines* → *Create Cinemachines Root* from the menu bar.
 * Choose *SEE* → *Cinemachines* → *Create Cinemachines Root* from the menu bar.

![Preferred way of creating a Cinemachines-Root](./images/cinemachines/cinemachines_root_creation2.jpg)

The editor may freeze for a moment while the asset database is updated.

![Inspector View of Cinemachines-Root](./images/cinemachines/cinemachines_root.png)

Name every component and game object that exists only for Cinemachine clearly, so that a camera rendering the player's viewport is not mistaken for one belonging to a Cinemachines scene.

> [!NOTE]
> Only one game object carrying a `Cinemachines Root` component can be active at a time.
> Where a scene holds more than one, all but the first are disabled.

<!-- navigation -->

---

[Overview](CinemachinesIndex) | [Creating and managing a Cinemachines scene](CinemachinesScene) →
