# Prerequisites for Compiling SEE
* Unity version as defined in README
* Visual Studio 2017 or 2019 (Community edition suffices) with C# and Unity Support package

# Known problems
* The `Game` tab in the Unity editor ignores user inputs (unable to move, rotate, etc.).

**Solution**: You probably paused the game. Either by pressing the pause button (see 1 in screenshot) or by enabling `Error Pause` (see 2 in screenshot). When paused, the `Game` tab won't respond to any user interaction.

![pause](https://user-images.githubusercontent.com/317428/113014065-24196080-9131-11eb-972a-86963a94b4cf.png)

# Use cases

There are currently three different use cases supported. 

1. One can visualize static information about a single version of a software.
2. One can visualize the static information about a series of versions of a software, that is, animate the history of static information.
3. One can visualize the runtime behaviour (dynamic call graph) post-mortem. 

There are different Monobehaviour components for each and also different prepared scenes. Details can be found below.

# Table of contents

* [Developer information](DeveloperInformation)
* [How to maintain this Wiki](WikiMaintenance)
* [Interactions in the game](Interactions)
* [Use case: Visualizing static information for only one version of a software](NonAnimatedScene)
* [Use case: Visualizing static information for a series of versions of a software](EvolutionAnimation)
* [Use case: Visualizing dynamic calls for only one version of a software](DynamicAnimation)
* [Video Recording](VideoRecording)
* [Related Research](RelatedResearch)

# Disable/enable VR support
* Windows=>"SteamVR Input"=>"Advanced Settings"=>"SteamVR Settings": Uncheck "Auto-enable VR"
* Edit=>"Project Settings"=>Player=>"XR Settings": Check/uncheck "Virtual Reality Supported"
