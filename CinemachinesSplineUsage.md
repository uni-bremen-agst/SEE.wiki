# Camera- and Object-Pathing with Splines

The Cinemachine- and Splines-Extension allow for Cinemachine-Cameras and other GameObjects to move on a Spline.  
For Spline Creation, refer to [Spline Creation](./cinemachines_create_spline.md) Chapter.

On a Single Spline you can have multiple Objects move a Spline, since no Collision should be used when moving Objects on a Spline.

## Assigning Spline-Path to Cinemachine-Camera

![Options for procedural positioning in the Cinemachine Camera](./images/cinemachines/cinemachines_camera-component_position-menu.png)

After defining a Spline for usage as a Path, create or configure a ```Cinemachine Camera``` to use said Spline for Pathing.
In order for the ```Cinemachine Camera``` to move along the assigned Spline, select the ```Spline Dolly```-Option under `Procedural Components` → `Position Control` in the ```Cinemachine Camera```-Component you like move along the Spline.
This will automatically create the required Component in the GameObject.  

![Options available inside the Cinemachine Spline Dolly Component](./images/cinemachines/cinemachine_camera-component_pathing01.png)

Inside the ```Cinemachine Spline Dolly```-Component, configure the Component to feature the Spline, by adding it under the ```Spline```-Property inside the Component.

After setting-up the Components, the ```Cinemachine Camera``` can now be moved along the Spline either automatically via the ```Automatic Dolly```-Property, or be set to a fixed Position.

Additionally, the user can apply an offset for the Camera, if the Spline itself should not be moved of its original position.

## Assigning Spline-Path to other Objects

In order to be able to move GameObjects other than a Cinemachine-Camera, some prerequisites are need to be fulfilled.
The GameObject or combined GameObject-Group, further referred to as ```the Subject```, that the Director wants to move along a defined Pathing via a Spline-Container, must contain a ```Cinemachine Spline Cart```-Component, in order to give said Object the options available with a Cinemachine-Camera, when selecting Spline-Pathing.
The ```Cinemachine Spline Cart```-Component behaves the same as the ```Cinemachine Spline Dolly```-Component, which is used for moving `Cinemachine Camera`-GameObjects along a Spline.
The Spline Cart is a more general Implementation of it.

After adding the ```Cinemachine Spline Dolly```-Component, set the Spline, which you want the ```the Subject``` to move along, under the ```Spline```-Property of the Component.
By setting-up the Components, ```the Subject``` can now be moved along the Spline either automaticaly via the ```Automatic Dolly```-Property, or be set to a fixed Position.

## Automatic Dolly Options

You can assign a ```Cinemachine Spline Dolly```- or a ```Cinemachine Spline Cart```-Component to be always positioned at a fixed Position and have it not updated, or have the position updated with a ```Automatic Dolly```-Method via the equally named Property.

There are multiple Methods of how the position can be determined, both already included with the Extension and a couple developed for SEE.

### Automatic Dolly Method -- None

This ```Automatic Dolly``` Method is self-explanatory.
This Method does not alter the Position at-all.

This Method can be used, if the Position is being updated elsewhere, using BehaivourScripts.

### Automatic Dolly Method -- Fixed Speed

With the ```Fixed Speed``` Automatic Dolly-method, you can apply, like the name suggests, a fixed speed to the current position of the Object, that is being moved on a Spline.

The Speed can be modified, either during editing the Project or dynamically via BehaviourScripts, by adjusting the ```Speed```-Property of the Method.

### Automatic Dolly Method -- Nearest Point to Target

If the Camera or Object, that is on a Spline-Path, should just closely follow their View-Target, defined via the ```Tracking Target```-Property under the ```Cinemachine Camera```-Component, then set the ```Automatic Dolly```-Method to ```Nearest Point to Target```.

This Method tries to find the closest Point to the ```Tracking Target```-Object on the assigned Spline.

The ```Search Resolution```-Property can affect the accuracy of the final Position, by segmenting the Spline into that many Segment, with (4) being the Default.
Increasing this Property may improve accuracy of the Position, may also result in increase of computational power.

Adjusting the ```Search Iteration```-Property affects the amount of Subdivision into multiple Segment, defined with the ```Search Resolution```-Property, being taken until determining the Position, defaulting to (2) Iterations.
Increasing the amount of Iterations will improve Accuracy in cost of increased computational power.

## Defining own Automatic Dolly Method -- ISplineAutoDolly Interface

A completely Custom Method can be implemented, by implementing the *ISplineAutoDolly*-Interface.

The following Methods need to be implemented, in order for this Custom-Method to be detected:

* ```bool SplineAutoDolly.ISplineAutoDolly.RequiresTrackingTarget;```
* ```float SplineAutoDolly.ISplineAutoDolly.GetSplinePosition(MonoBehaviour sender, Transform target, SplineContainer spline, float currentPosition, PathIndexUnit positionUnit, float deltaTime);```
* ```void SplineAutoDolly.ISplineAutoDolly.Reset();```
* ```void SplineAutoDolly.ISplineAutoDolly.Validate();```

An example Implementation of the ```ISplineAutoDolly``` can be found as the *SimpleSpeedController* under ```Assets/SEE/Cinemachines/Dolly/SimpleSpeedController.cs```.