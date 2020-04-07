# Prerequisites for Compiling SEE
* Unity version 2019.3.8f1
* Visual Studio 2017 or 2019 (Community edition suffices) with C# and Unity Support package

# Known problems
* For large cities with deeply nested node hierarchies, there is a periodic lag during game play when the game is played in the Unity editor without option "Maximize On Play". The problem can be avoided by activating "Maximize On Play". The problem seem to be the NodeRefs requiring the Unity editor to run long-lasting internal updates. Apparently, this problem has occurred only in very recent versions of Unity.

# Use cases

There are currently three different use cases supported. 

1. One can visualize static information about a single version of a software.
2. One can visualize the static information about a series of versions of a software, that is, animate the history of static information.
3. One can visualize the runtime behaviour (dynamic call graph) post-mortem. 

There are different Monobehaviour components for each and also different prepared scenes. Details can be found below.

# Table of contents

* [Developer information](DeveloperInformation)
* [Navigation in the game](GameNavigation)
* [Use case: Visualizing static information for only one version of a software](NonAnimatedScene)
* [Use case: Visualizing static information for a series of versions of a software](EvolutionAnimation)
* [Use case: Visualizing dynamic calls for only one version of a software](DynamicAnimation)
* [Video Recording](VideoRecording)

# Disable/enable VR support
* Windows=>"SteamVR Input"=>"Advanced Settings"=>"SteamVR Settings": Uncheck "Auto-enable VR"
* Edit=>"Project Settings"=>Player=>"XR Settings": Check/uncheck "Virtual Reality Supported"
