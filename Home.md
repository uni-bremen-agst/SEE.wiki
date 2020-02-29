# Prerequisites for Compiling SEE
* Unity version 2019.2.15f1
* Visual Studio 2017 or 2019 (Community edition suffices) with C# and Unity Support package

# Known problems
* For large cities with deeply nested node hierarchies, there is a periodic lag during game play when the game is played in the Unity editor without option "Maximize On Play". The problem can be avoided by activating "Maximize On Play". The problem seem to be the NodeRefs requiring the Unity editor to run long-lasting internal updates. Apparently, this problem has occurred only in very recent versions of Unity.

# Table of contents

[Animation of the Code Evolution](Evolution Animation)

# 3d 360° Video Production
* Plugin Unity Recorder (can be installed by the Unity package manager when preview packages are enabled through the "Advanced" menu
* Add script ScriptableCamera.cs as a component to MainCamera in the scene. Enter path of camera through the Inspector window as parameters of this script. Enable this script and disable the FlyCamera.cs script attached to the camera, too.
* Open Recorder window through menu "Window=>General=>Recorder".
* Add new recorder through button "Add New Recorders" in Recorder window selecting "Movie".
* Select "360 View" for "Capture".
* Select "MainCamera" as a "Source".
* Set W=2048 and H=4096 as "360 View Output" and W=2048 as "Cube Map".
* Start recording (you may tick "Exit Playmode").
* Upload video to YouTube as described [here](https://support.google.com/youtube/answer/6178631?hl=de).

# Disable/enable VR support
* Windows=>"SteamVR Input"=>"Advanced Settings"=>"SteamVR Settings": Uncheck "Auto-enable VR"
* Edit=>"Project Settings"=>Player=>"XR Settings": Check/uncheck "Virtual Reality Supported"
