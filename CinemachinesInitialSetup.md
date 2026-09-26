# Setting up a Unity scene for Cinemachine

Unity's Cinemachine package lets game makers and filmmakers create and manage cutscenes, animations and automated camera movements. To record video clips in a Unity scene, the scene must hold certain game objects, which is what our framework creates for you.

To set them up, use any one of the following:

 * Choose *GameObject* → *SEE* → *Cinemachines* → *Add Cinemachines Root* from the menu bar.
 * Choose *SEE* → *Cinemachines* → *Add Cinemachines Root* from the menu bar.

![Adding a Cinemachines root from the SEE menu](./images/cinemachines/cinemachines_root_creation.jpg)

It may take a moment until the asset database is updated. In the GameObject hierarchy a new GameObject named "CinemachinesRoot" should show up. Select it and you should see the following components in the Unity Inspector.

![A Cinemachines root in the inspector](./images/cinemachines/cinemachines_root.png)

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
