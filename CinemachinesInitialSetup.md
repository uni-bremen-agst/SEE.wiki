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

> [!WARNING]
> **What you make with this framework does not belong in git.**
>
> The Cinemachines root, the scenes beneath it, the folders they own under `Assets/Cinemachines/Scenes` with their timelines and signals, and any backup prefabs are the working material of one video and one person. They are of no use to anyone else and would only be in the way.
>
> Git does not ignore any of it, so keeping it out of a commit is yours to do. Read what `git status` reports before you stage anything, and never stage a whole directory without looking.
>
> The framework itself is a different matter and is in git already: the scripts, the prefabs under `Assets/Resources/Prefabs/Cinemachines`, the user-interface assets and the two shared render textures. Those you neither add nor remove.

<!-- navigation -->

---

[Overview](CinemachinesIndex) | [Creating and managing a Cinemachines scene](CinemachinesScene) →
