# Backing up and restoring

Three different things are called a backup here. They answer different worries, and reaching for the wrong one costs an afternoon.

| | What it holds | What it is for |
| --- | --- | --- |
| **Root backup** | The whole Cinemachines root: brains, control camera, and every scene under it | Taking the filming out of a Unity scene that has to be committed without it |
| **Scene backup** | One Cinemachines scene | Carrying a piece of filming into a *different* Unity scene |
| **Play-mode backup** | The root as it stood when you left play mode | Getting back adjustments the editor would otherwise throw away |

The first two you ask for, and they stay in the project until you delete them. The third is taken for you, and using it consumes it.

## Taking the filming out of a Unity scene

*SEENewWorld* is under version control and goes into the build, so the apparatus of a video has no business being left in it. Setting that apparatus up is most of the work, though, and the same shot is usually wanted again after the city changes. Store the root, clear the scene, bring the root back when you need it.

### Storing the root

Select the *CinemachinesRoot* game object and press **Backup Cinemachines Root**. It writes a prefab under `Assets/Resources/Prefabs/Cinemachines/Roots`, named for the Unity scene and the root, and the console says where.

Everything under the root goes with it: the brains, the control camera, and each Cinemachines scene with its cameras, splines, focus objects and signal receiver. The brains and the control camera matter here more than they look. *Add Cinemachines Root* rebuilds them from prefabs, so anything you have tuned on them — a brain's default blend, the picture-in-picture arrangement — is kept by a root backup and by nothing else.

### Clearing the Unity scene

Select *CinemachinesRoot* in the hierarchy, delete it, and save the Unity scene.

Deleting the game object touches no asset: the scene folders under `Assets/Cinemachines/Scenes` stay where they are, and git ignores them, so nothing of them reaches the repository either way.

**Delete Scene** and **Reset Cinemachines** would go further and remove those folders, timelines and signals and all. That is safe once a backup exists, a backup holding copies of its own, but it is more than clearing the Unity scene calls for, and it cannot be undone. Deleting the game object is the lighter and the more reversible of the two.

### Bringing it back

Choose *SEE* → *Cinemachines* → *Add Cinemachines Root from Backup* and pick the prefab. The root is rebuilt with all its scenes, each given a folder of its own, and detached from the prefab, so working on the restored root leaves the backup as it was.

The entry refuses where the Unity scene already holds a root, only one being supported. Delete the one that is there first — from the hierarchy, as above.

### What comes back, and what does not

The timelines and the signals come back, because a backup holds copies of its own, written beside the prefab, and restoring copies them into the folder the restored scene is given. So the backup does not depend on the scene it was made from — deleting that scene afterwards leaves it whole — and the restored scene does not depend on the backup: restore one twice and you have two videos that can be edited apart. The two render textures are project assets and were never in question.

References pointing *out* of the root and into the Unity scene are the awkward case — a camera whose **Tracking Target** is a building of the city, a signal reaction calling a method on the code city. A prefab cannot hold a reference to an object of a scene, so these are dropped as it is written. What is kept in their place is a note of each: the game object that held it, the property it sat in, and the name of the object it pointed at.

Restoring uses those names. Where the Unity scene holds exactly one object of the name recorded, the reference is put back and the console says what it now points at. Where it does not, the property is left empty, and a warning names the game object needing attention and why nothing could be done for it — nothing of that name, or several of it, or the property no longer there. The dialog counts both and lists only what is left to do.

> [!NOTE]
> Exactly one. Two objects of a name would make it a guess, and a guess that looks like a restoration is worse than an empty property, which at least shows that something is wanted there.

This is what makes the whole exercise pay off for the case it was built for. Re-shooting after a change to the code city works because a rebuilt city gives the same names to the same code: the building called `T:SEE.Utils.Filenames@…` is that class however the city is drawn, so a camera set to track it finds it again. And where a warning does appear it is usually telling you something true about the change — that the class a shot was built around is no longer there.

## Keeping a single scene

[Backup Scene](CinemachinesScene#backing-a-scene-up), on a Cinemachines scene rather than on the root, writes that one scene to a prefab under `Assets/Resources/Prefabs/Cinemachines/Scenes`. **Add Scene from Backup**, on a root, brings it back into whichever root is in front of you.

That is the one thing a root backup cannot do: a root backup restores a root, and a Unity scene may hold only one. Use a scene backup to carry a piece of filming somewhere else, or to keep a take you are happy with while you try another.

## Where the backups live

Both prefab folders and the scene folders under `Assets/Cinemachines/Scenes` are ignored by git. What the framework *is* belongs in the repository; what a director generates with it does not. So a backup is yours: it stays on your machine, and a colleague pulling your branch has none of it. Add one to the repository deliberately if you mean to share it, or keep it somewhere of your own.

## Recovering changes made in play mode

This one is not about keeping anything. It exists because Unity throws your work away: anything you change while the game is running — a camera nudged into a better position, a spline knot moved, a speed adjusted — is discarded the moment you leave play mode. The framework saves the Cinemachines root just before that happens, so the changes can be put back.

### What is saved, and when

On leaving play mode, the Cinemachines root of every loaded Unity scene is written to the editor's own settings, one backup per Unity scene. A dialog then names the scenes that have one. If no scene held a Cinemachines root, nothing is saved and no dialog appears.

Only the Cinemachines root is saved. Anything you changed elsewhere in the scene while playing is gone, as it always was.

### Seeing what is waiting

*SEE* → *Cinemachines* → *Show Restorable Cinemachines Roots* lists the Unity scenes that have one waiting, and says plainly when none has. It is the same list the dialog shows on leaving play mode, available whenever you want it.

### Recovering

Open the Unity scene it belongs to and choose *SEE* → *Cinemachines* → *Recover Play-Mode Changes*. The entry is greyed out unless the scene in front of you has one, so it cannot be applied to the wrong scene.

You are asked to confirm, and then:

* The root already in the scene is renamed to *… - Backup*, deactivated and its component disabled. Nothing is destroyed, so you can compare the two or change your mind.
* The saved root is rebuilt beside it.
* The saved copy is then discarded. There is one per Unity scene, and recovering consumes it.

The disabled old root stays in the scene until you remove it. Delete it once you are satisfied, or they will accumulate.

### What does not come back

> [!IMPORTANT]
> References to objects outside the Cinemachines root do not survive. A camera whose **Tracking Target** is a building of the city refers to that building by a number that means nothing once the editor has reloaded, and no such reference can be found again.

Those properties are left holding whatever the rebuilt component came with, rather than being emptied, so a stale reference looks much like a good one. This is the opposite of a root backup, which empties them and hands you the list. The dialog shown afterwards says as much. Go through the timelines and the cameras and name their targets again before carrying on.

References *within* the root — a camera to a spline of the same scene, a signal to its receiver — are matched up and do come back.

### Where it lives

In the editor's own settings on your machine, not in the project. Three things follow, all worth knowing before you rely on it:

* It does not travel. A colleague pulling your branch has none, and neither do you on another machine.
* It is not in git, and nothing about it is committed.
* It is filed under the **name** of the Unity scene. Two projects holding a scene of the same name share the entry, and the one written later wins.

It is a way back from an afternoon's fiddling in play mode, not a way of keeping anything. For keeping, back up the root or the scene.

<!-- navigation -->

---

← [Recording a scene with the Recorder package](CinemachinesExportRecorderClips) | [Overview](CinemachinesIndex)
