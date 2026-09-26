# Backing up and restoring

Two different things are called a backup here, and they answer different worries.

**A scene backup** is one you ask for: [Backup Scene](CinemachinesScene#backing-a-scene-up) writes a Cinemachines scene to a prefab that stays in the project until you delete it. Use it to keep a piece of filming you are happy with, or to carry it to another Unity scene.

**A play-mode backup** is taken for you, and exists because Unity throws your work away. Anything you change while the game is running — a camera nudged into a better position, a spline knot moved, a speed adjusted — is discarded the moment you leave play mode. The framework saves the Cinemachines root just before that happens, so the changes can be put back.

The rest of this page is about the second.

## What is saved, and when

On leaving play mode, the Cinemachines root of every loaded Unity scene is written to the editor's own settings, one backup per Unity scene. A dialog then names the scenes that have one. If no scene held a Cinemachines root, nothing is saved and no dialog appears.

Only the Cinemachines root is saved. Anything you changed elsewhere in the scene while playing is gone, as it always was.

## Seeing what can be restored

*SEE* → *Cinemachines* → *Show Restorable Cinemachines Roots* lists the Unity scenes that have a backup waiting, and says plainly when none has. It is the same list the dialog shows on leaving play mode, available whenever you want it.

## Restoring

Open the Unity scene the backup belongs to and choose *SEE* → *Cinemachines* → *Restore Cinemachines Root*. The entry is greyed out unless the scene in front of you has a backup, so it cannot be applied to the wrong scene.

You are asked to confirm, and then:

* The root already in the scene is renamed to *… - Backup*, deactivated and its component disabled. Nothing is destroyed, so you can compare the two or change your mind.
* The saved root is rebuilt beside it.
* The saved copy is then discarded. There is one backup per Unity scene, and restoring consumes it.

The disabled old root stays in the scene until you remove it. Delete it once you are satisfied, or they will accumulate.

## What does not come back

> [!IMPORTANT]
> References to objects outside the Cinemachines root do not survive. A camera whose **Tracking Target** is a building of the city refers to that building by a number that means nothing once the editor has reloaded, and no such reference can be found again.

Those properties are left holding whatever the rebuilt component came with, rather than being emptied, so a stale reference looks much like a good one. The dialog shown after restoring says as much. Go through the timelines and the cameras and name their targets again before carrying on.

References *within* the root — a camera to a spline of the same scene, a signal to its receiver — are matched up and do come back.

## Where the backup lives

In the editor's own settings on your machine, not in the project. Three things follow, all worth knowing before you rely on it:

* It does not travel. A colleague pulling your branch has no backup, and neither do you on another machine.
* It is not in git, and nothing about it is committed.
* It is filed under the **name** of the Unity scene. Two projects holding a scene of the same name share the entry, and the one written later wins.

It is a way back from an afternoon's fiddling in play mode, not a way of keeping anything. For keeping, use [Backup Scene](CinemachinesScene#backing-a-scene-up).

<!-- navigation -->

---

← [Recording a scene with the Recorder package](CinemachinesExportRecorderClips) | [Overview](CinemachinesIndex)
