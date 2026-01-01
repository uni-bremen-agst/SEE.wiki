# Third-Party Components

This page describes how to integrate the third-party components SEE depends upon.

## Folder where to install all third-party components

All third-party components should be installed in `Assets/Plugins` so that they become part of your Git LFS.

All content in `Assets/Plugins` will be checked into our Git LFS automatically. Developers do not need to do anything.

## MediaPipe Plugin

The [MediaPipe Plugin](https://github.com/homuler/MediaPipeUnityPlugin) gives us access to Google's [MediaPipe](https://github.com/google-ai-edge/mediapipe). We are using it to detect hand and face landmarks to capture the gestures and mimics of our users based on a camera. These data are used to animate a player's avatar accordingly.

The plugin can be found [here](https://github.com/homuler/MediaPipeUnityPlugin/releases). Download and install the Unity plugin (e.g., [ MediaPipeUnity.0.16.3.unitypackage](https://github.com/homuler/MediaPipeUnityPlugin/releases/download/v0.16.3/MediaPipeUnity.0.16.3.unitypackage).

### Folder location
The Unity plugin originally installs its files in the top-level `Packages` folder. We moved the assets of this plugin to folder `Assets/Plugins/MediaPipeUnity`.

### Necessary changes after install

To make the samples in `Assets/Plugins/MediaPipeUnity/Samples` work, it is necessary to adjust the value of the field `_AssetPathRoot` in `Assets/Plugins/MediaPipeUnity/Runtime/Scripts/Unity/ResourceManager/LocalResourceManager.cs` from `"Packages/com.github.homuler.mediapipe/PackageResources/MediaPipe"` to `"Assets/Plugins/MediaPipeUnity/PackageResources/MediaPipe"`.

The `Tests` folder should be removed. Many of the tests contained therein fail because of missing native methods not contained the dynamic libraries shipped with the plugin. Some of the tests even crash the Unity editor. Moreover, it should ne be our duty to test the plugin.