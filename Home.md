# Prerequisites for Compiling SEE
* Unity version 2019.3.7f1
* Visual Studio 2017 or 2019 (Community edition suffices) with C# and Unity Support package

# Known problems
* For large cities with deeply nested node hierarchies, there is a periodic lag during game play when the game is played in the Unity editor without option "Maximize On Play". The problem can be avoided by activating "Maximize On Play". The problem seem to be the NodeRefs requiring the Unity editor to run long-lasting internal updates. Apparently, this problem has occurred only in very recent versions of Unity.

# Table of contents

[Developer information](DeveloperInformation)

[Showing only one version of a Code City](NonAnimatedScene)

[Animation of the City Evolution](EvolutionAnimation)

[Video Recording](VideoRecording)

# Disable/enable VR support
* Windows=>"SteamVR Input"=>"Advanced Settings"=>"SteamVR Settings": Uncheck "Auto-enable VR"
* Edit=>"Project Settings"=>Player=>"XR Settings": Check/uncheck "Virtual Reality Supported"
