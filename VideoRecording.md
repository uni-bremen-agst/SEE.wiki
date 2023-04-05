# 3d 360° Video Production

* Plugin Unity Recorder (can be installed by the Unity package manager
  when preview packages are enabled through the "Advanced" menu
* Add script ScriptableCamera.cs as a component to MainCamera in the
  scene. Enter path of camera through the Inspector window as
  parameters of this script. Enable this script and disable the
  FlyCamera.cs script attached to the camera, too.
* Open Recorder window through menu "Window=>General=>Recorder".
* Add new recorder through button "Add New Recorders" in Recorder
  window selecting "Movie".
* Select "360 View" for "Capture".
* Select "MainCamera" as a "Source".
* Set W=2048 and H=4096 as "360 View Output" and W=2048 as "Cube Map".
* Start recording (you may tick "Exit Playmode").
* Upload video to YouTube as described
  [here](https://support.google.com/youtube/answer/6178631?hl=de).
