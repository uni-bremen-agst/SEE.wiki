# Prerequisites for Compiling SEE
* Unity version as defined in README
* Visual Studio 2017 or 2019 (Community edition suffices) with C# and Unity Support package

# Known problems

Have a look at [Troubleshooting](Troubleshooting).

# Use cases

There are currently three different use cases supported. 

1. One can visualize static information about a single version of a software.
2. One can visualize the static information about a series of versions of a software, that is, animate the history of static information.
3. One can visualize the runtime behaviour (dynamic call graph) post-mortem. 

There are different Monobehaviour components for each and also different prepared scenes. Details can be found below.

# Table of contents

* [Projekttag](Projekttag)
* [Developer information](DeveloperInformation)
* [User information](UserInformation)
* [How to maintain this Wiki](WikiMaintenance)
* [Interactions in the game](Interactions)
* [How to enable speech recognition](SpeechRecognition)
* [Use case: Visualizing static information for only one version of a software](NonAnimatedScene)
* [Use case: Visualizing static information for a series of versions of a software](EvolutionAnimation)
* [Use case: Visualizing dynamic calls for only one version of a software](DynamicAnimation)
* [New ideas for future extensions](NewIdeas)
* [Integration with Axivion Suite](AxivionSuite)
* [GXL Format](GXL)
* [Video Recording](VideoRecording)
* [Related Research](RelatedResearch)

# Disable/enable VR support
* Windows=>"SteamVR Input"=>"Advanced Settings"=>"SteamVR Settings": Uncheck "Auto-enable VR"
* Edit=>"Project Settings"=>Player=>"XR Settings": Check/uncheck "Virtual Reality Supported"
