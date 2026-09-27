# Setting up a Unity scene for Cinemachine

Unity's Cinemachine package lets game makers and filmmakers create and manage cutscenes, animations and automated camera movements. To record video clips in a Unity scene, the scene must hold certain game objects, which is what our framework creates for you.

To set them up, use any one of the following:

 * Choose *GameObject* → *SEE* → *Cinemachines* → *Add Cinemachines Root* from the menu bar.
 * Choose *SEE* → *Cinemachines* → *Add Cinemachines Root* from the menu bar.

![Adding a Cinemachines root from the SEE menu](./images/cinemachines/cinemachines_root_creation.jpg)

It may take a moment until the asset database is updated. In the GameObject hierarchy a new GameObject named `CinemachinesRoot` should show up. Select it and you should see the following components in the Unity Inspector.

![A Cinemachines root in the inspector](./images/cinemachines/cinemachines_root.png)

Name every component and game object that exists only for Cinemachine clearly, so that a camera rendering the player's viewport is not mistaken for one belonging to a Cinemachines scene.

## What the root does

The `Cinemachines Root` component carries a button for each of them.

**Add Structure** builds the brains, the control camera and the folders the framework needs. It is shown only while the root is uninitialised, and a root initialises itself when the game is first run, so most of the time it is not there. **Reset Cinemachines** takes all of that apart again — and with it every scene folder of this Unity scene, timelines and signals included.

**Scene Name** and **Add Scene** make a Cinemachines scene, which is where the filming itself is arranged. See [Creating and managing a Cinemachines scene](CinemachinesScene).

**Backup** and **Add Scene from Backup** bring a single stored scene back into this root.

**Backup Cinemachines Root** stores the whole root — the brains, the control camera and every scene beneath them — as a prefab. That is what to use before a Unity scene is committed without any filming in it; the root is brought back afterwards from *SEE* → *Cinemachines* → *Add Cinemachines Root from Backup*. See [Backing up and restoring](CinemachinesBackupRestore), which covers the round trip and what does not survive it.

> [!NOTE]
> Only one game object carrying a `CinemachinesRoot` component can be active at a time.
> Where a scene holds more than one, all but the first are disabled.

> [!IMPORTANT]
> **What you make with this framework does not belong in git, and mostly keeps itself out.**
>
> The folders the scenes own under `Assets/Cinemachines/Scenes`, with their timelines and signals, and the backup prefabs under `Assets/Resources/Prefabs/Cinemachines/Scenes` and `.../Roots`, are all ignored. They are the working material of one video and one person, so they stay on your machine. Add one deliberately if you mean a colleague to have it.
>
> The framework itself is a different matter and is in git already: the scripts, the prefabs under `Assets/Resources/Prefabs/Cinemachines`, the user-interface assets and the two shared render textures. Those you neither add nor remove.
>
> **The root in the hierarchy is the exception, and the one to watch.** It lives in the Unity scene's own file, which *is* in git, so nothing ignores it on your behalf. Take it out before committing a scene: back the root up, delete it from the hierarchy, and save. See [Backing up and restoring](CinemachinesBackupRestore).

<!-- navigation -->

---

[Overview](CinemachinesIndex) | [Creating and managing a Cinemachines scene](CinemachinesScene) →
