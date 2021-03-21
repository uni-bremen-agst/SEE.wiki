# Use case: Visualizing dynamic calls for only one version of a software

**IMPORTANT NOTE: This page needs update to integrate JGL**

## Preparing the scene

You will find a Unity scene prepared for animating the dynamic calls of a single version of a software in Assets/Scenes/Dynamic.unity.

If you want to create your own scene, follow steps described next.

### Preparations shared with non-animated code cities

Take the [steps that are required for non-animated code cities for a single version of a software](NonAnimatedScene) first.

### Preparation specific this use case

Add an empty game object to the scene. Add a component SEEDynCity to this game object.

## Configure the SEEDynCity

Select your game object in the hierarchy. Make your adjustments to the component SEEDynCity in the inspector that are described for [software cities for static information of a single version](NonAnimatedScene).

In addition to that, you should select the directory in which your data files are located as _Data path prefix_. The meaning of _GXL file_ and _CSV file_ is described [elsewhere](NonAnimatedScene). The only specific attribute you need to set is the path to the file containing the dynamic information as the attribute _DYN file_. 

After you finished your settings, you can press the _Load City_ button to create the city. Then you can start the game.

## Playing the game in a DYN City

You can freely [navigate](GameNavigation) within the scene as normal. To start the animation of the dynamic calls, hit the _Enter_ key. Then press key _+_ to move one step forward in time or key _-_ to go one step back. To exit the animation, you simply press the _Enter_ key again.

| Key     | Effect               |
|:-------:|----------------------|
| _Enter_ | toggle execution     |
|  +      | one step forward     |
|  -      | one step back        |

## Playing the game in a JGL City

There are two different modes: manual and automatic. In manual mode, the
next line is executed on demand. In automatic mode, the execution continues
until the last (or first) statement is reached or the mode is exited.
To toggle between both modes, use key _F_. The inital mode is _manual_.

### Controls in automatic mode:

| Key        | Effect                                  |
|:----------:|-----------------------------------------|
| I          | toggle automatic/manual execution mode  |
| O          | toggle execution order (foward/backward)|
| arrow down | half the execution speed                |
| arrow up   | double the execution speed              |

### Controls in manual mode:

| Key | Effect                                    |
|:---:|-------------------------------------------|
| I   | toggle automatic/manual execution mode    |
| B   | execute until next breakpoint is reached  |
| #   | execution is back to very first statement | 
| <   | execute previous statement                |
| >   | execute next statement                    |

