# Preparing a scene without animation

This page describes how to set up an ordinary code-city scene without evolution animation. If you want to animate the evolution of a city, follow the steps described [here](EvolutionAnimation).

The scene MainScene contains all the necessary objects already. You can use it as a starting point for your own scene.

## Game Objects normally required

Your scene must contain the following game objects:
* An instance of a CScape City prefab if you want to use CScape buildings.
* A Directional Light.
* An EventSystem.
* A UI Canvas with a text field child named "Objectname". The latter is required to show the name of a selected object.
* A VRPlayer as an instance of the player rig prefab by SteamVR (Assets/SteamVR/InteractionSystem/Core/Prefabs/Player.prefab). Attached to it must be the SEE's Actor, input device, and action components (see below). The name of that game object must be "VRPlayer".
* A game object named "GamepadPlayer" with a Camera (its culling mask must exclude UI) and SEE's Actor, input device, and action components (see below).
* A game object named "DesktopPlayer" with a Camera and SEE's Actor, input device, and action components (see below).
* A game object named "PlayerSettings" with SEE's PlayerSetting component.
* A game object named "InControl" created by the menu "GameObject=>InControl=>Manager". This object is required to support gamepads and touchscreens with virtual gamepad controllers. It must have the following child game objects: "Touch Camera", "Touch Stick Left", "Touch Stick Right", and "Touch Button Control". These implement the virtual controllers for touchscreens. They can be created by "GameObject=>InControl=>Touch=>Manager" and then in the inspector when you click on the "InControl" object through the buttons "Create Button Control" and "Create Stick Control". The "Touch Stick Left" should have "Left Stick" as option "Target" and the "Touch Stick Right" should have "Right Stick" as option "Target". The "Touch Button Control" must have "Left Trigger" as option "Target". The targets are the actions defined in Unity's input manager (these were added by InControl)
* A game object named "ChartManager" tagged by "ChartManager" with a component that is an instance of class ChartManager and another component that is an instance of class Animator (the attribute Controller of this Animator must be the ChartManager component -- its sibling). This game object must have a child game object named "ChartsVR" that has a component of class ChartPositionVr attachted to it (the attribute Camera Transform must refer to the transform of the VR Camera). For your convenience, a prefab "ChartManager" exists that you may add to the scene.

If you want to (optional, purely for the aesthetics), you can select "Window=>Rendering=>Lighting Settings" to open the lighting settings. Click on the right dotted circle next to the field "Skybox Material" to select WispySkyboxMat.

## Configuring actor, input devices, and actions

### Actor

Every player object (VRPlayer, DesktopPlayer, GamepadPlayer) must have an Actor component.  An actor 
defines the reactions of the player on input stimuli. It maps input devices onto high-level actions, 
such as movements or selections, requiring and reacting to these inputs. This mapping can be specified 
by the user in the inspector. For instance, in a desktop environment, input of input devices
based on mice or keyboards are mapped onto the respective actions in that kind of environment. 
In a virtual reality environment, on the other hand, input from VR controllers based on SteamVR
will be mapped onto actions that may be specific to this kind of environment.

The implementation of high-level actions may be specific to the
kind of environment (e.g., how feedback is given when the player
selects an object) and may also require particular kinds of
inputs (e.g., 2D or 3D directions). Hence, the mapping between
input devices and actions is not arbitrary.

The reactions of an Actor may depend upon the state of the player or other circumstances.

### Input Devices

An input devices abstracts from the low-level details of the different kinds of controls which 
depend upon the environment such as keyboard and mouse, touch screen,
gamepads, or virtual reality controllers. The input devices also 
hide the concrete implementation (input for virtual reality is
derived from SteamVR, other data may be derived from Unity's Input
System or InControl). An input device also lifts the abstraction
from low-level controls (e.g., a trigger is pressed) to higher-level
actions (a throttle is activated to give gas).

### Actions

An action implements the behavior as a reaction of an actor onto certain input. 
They represent higher-level operations of a player such as movements, selections, and the like.
Some aspects of an actor may be specific to the environment such as VR, Desktop with keyboard
and mouse, or Gamepads, in which case subclasses are introduced. The common behavior is
implemented in a super class for an action and the specifics in subclasses derived from it.
For instance, during selection in VR a ray is visualized to indicate the direction of the
selection pointer, while no such feedback is given in a Desktop where the player could simply
select an object through the mouse position.

Actions do not access SteamVR, InControl, or Unity's Input System. Instead, they use the higher-level input
devices assigned to them to retrieve their necessary input data. The mapping of input devices
onto actions is specified in an actor (via the Inspector).

### Connecting input devices and actions

The Actor component allows a user to connect input devices and actions in the inspector. There
is a slot for each kind of input device and supported action. Tool tips explain the purpose 
of those slots.

The connection between input devices and actions is not arbitrary. As stated above, some actions
implement specifics of a particular environment. For instance, there is an XRSelection action intended for
virtual reality environments which gives visual feedback during selection by a ray visualization. It
expects 3D directions from an XRDirection input device.

The actions and input devices must be added as components of the player game object holding the Actor component.
Some of these can be further configured. For instance, an XRDirection input device requires the player's hand
use to give a direction. Once added and configured, the input devices and actions can be assigned to the slots of the Actor component.

The following assignments make sense.

DesktopPlayer:

[[images/desktopPlayer.png]]

GamepadPlayer:

[[images/gamepadPlayer.png]]

VRPlayer: 

[[images/vrPlayer.png]]

### Specifying the environment

The object "Player Settings" allows you to select the environment in which the game is run in the property "Player Input Type". "Desktop" refers to a classic desktop environment with keyboard and mouse. "Touch Gamepad" is intended for gamepad controllers. If you have a touch screen, virtual controllers will be available on the screen and the system will react to touches. "VR" is intended for virtual reality environments with head-mounted displays (HMD) and VR controllers.

## Add a GameObject with a SEECity or SEECityRandom component (scripts)

Add an empty GameObject to your city. Give it a meaningful name.

If you want to create a city for a graph that you can load from disk (in GXL format), add a component SEECity to the GameObject you just created. The prefix of the path where the GXL file is located can be set as "Data path prefix". There is a "Select" button next to the text field allowing you to choose a directory. The path prefix must end with a directory separator. The name of the GXL file can be entered in the text field labeled by "GXL file". If your GXL file also has a CSV file with metrics you want to import, you can specify its name in the text field labeled "CSV file". The CSV file is optional.

If you want to create a random graph instead, add a component SEECityRandom to your GameObject. You can specify the type of nodes for inner nodes and leafe nodes, the type of edges between either inner nodes or leaf nodes, the number of inner nodes and leaf nodes as well as the respective edge densities. The edge density is a value between 0 and 1 specifying the likelihood of existence of an edge between any pair of nodes. In addition to that, you can determine the names of leaf node attributes and two parameters for creating their values randomly. The two parameters are the mean and standard deviation of a normal distribution from which to draw the values randomly. These parameters allow you to control the metric values. Which of these metrics you want to visualize and how is defined in the section at the top of the inspector of this component as explained in the following.

## Location and scale of the generated city

The game object where the instance of an AbstractCity is attached to as a component defines the position and scale of the generated code city. More precisely, the width along the x axis of the containing game object specifies the width of the generated city. The position of the generated city is the center of the containing game object.

## Attributes of leaf nodes

* **Width** is the leaf node metric attribute (must be numeric) determining the width (x co-ordinate) of the game object created for a leaf node.
* **Height** is the leaf node metric attribute (must be numeric) determining the height (y co-ordinate) of the game object created for a leaf node.
* **Depth** is the leaf node metric attribute (must be numeric) determining the depth (z co-ordinate) of the game object created for a leaf node.
* **Style** is the leaf node metric attribute (must be numeric) determining the style of the game object created for a leaf node. The interpretation of "style" depends upon the kind of visual object you choose for a leaf node. If you select blocks, the style determines a color gradient from white to red. If you choose CScape buildings instead, the style determines the facade of the building.

## Attributes of inner nodes

* **Style** is the inner node metric attribute (must be numeric) determining the style of the game object created for an inner node. The style determines a color gradient from white to red.

## Nodes and Node Layout

* **Leaf nodes** determines the kind of visual object to be created for a leaf node. In case of "Blocks", cubes will be used. In case of "Buildings", more realistic CScape buildings will be used instead.
* **Inner nodes** determines the kind of visual object to be created for an inner node: Blocks (cubes), Rectangles (a line forming a rectangle), Donuts (a circular Donut chart with additional metrics), Circles (a line forming a circle), and Cylinders. If you choose "Empty", no game object will be created for an inner node.
* **Node Layout** determines the node layout, that is, how the nodes will be positioned in the scene (see below).
* **Z-score scaling** allows you to have the metric values be normalized by the z-score normalization. This normalization enables you to make direct comparisons between two different types of metrics. Some metrics may have a very large value range and some others only a very narrow small value range. Without normalization the dimensions of the game objects representing leaf nodes, will be very different in such a case. With normalization, the dimensions can be compared to each other. The normalization will also smooth out the values. If you do not select this option, the selected dimension of a node will be a linear interpolation between 0 and the maximal value of the metric selected for this dimension.
* **Show erosions** allows you to show the number of software erosions as a set of icons above the game object for leaf nodes. The size of those icons is a linear interpolation between 0 and the maximal number of the respective kind of erosion depicted by the icon. The icons are stacked above the game building according their size.

### Node layouts

The available node layouts fall into two different categories: (1) flat and (2) hierarchical. Flat layouts do not show the structure of the software, while hierarchical give you insights into the structure. 

**Flat layouts**

You should select "Empty" for inner nodes when you select a flat layout in general because you will likely not want to mix leaves and inner nodes (although you are not forced to do so).

* **Manhattan** lays out the nodes in as a matrix in alphabetical order of the linknames of the nodes. The matrix has the same number of game objects in each row.
* **Flat Rectangle Packing** strings the nodes together in a very compact way so as to minimize the space required for the city. The order for placing the nodes is chosen heuristically to achieve this effect: in descending order of the nodes width and depth.

**Hierarchical layouts**

Hierarchical show the nesting of inner nodes and leaves. There is generally a dependency between a hierarchical layout and the kinds of game objects to be created for inner nodes. For instance, Circles should be used for Balloon and Circle Packing, Blocks for EvoStreets, and Rectangles for TreeMap.

* **Circle Packing** The hierarchy of the software is depicted as nested circles where the nodes within a circle are put as close together as possible so the the radius of the outer circles is as small as possible. Recommended game object for inner nodes: Circles.
* **Balloon** The hierarchy of the software is depicted as nested circles where the nodes within a circle are placed on an inner circle. This way the inner part of a circle remains empty. This space can be used for Donut charts. Recommended game objects for inner nodes: Circles or Donuts.
* **EvoStreets** The hierarchy is shown as branching streets. The top level node is depicted as the widest street. At each deeper level, streets are forked orthogonally with decreasing street width. The leaves are placed along the street they belong to. Recommended game object for inner nodes: Blocks.
* **TreeMap** The hierarchy is shown as nested rectangles in a very compact given rectangular space. Recommended game object for inner nodes: Rectangles.

## Edges and Edge Layout

* **Edge layout** allows you to determine how edges should be drawn (see below).
* **Edge width** defines the width of the lines drawn for edges.
* **Edges above blocks** determines whether edges are draw above the game objects from roof to roof. If you are not selecting this option, the edges will be drawn underneath the game objects from their grounds to grounds, that is, below the city.
* **Bundling tension** specifies the tension by which hierarchically bundled edges are attracted. The value must be in the range from 0 to 1, where 0 results in straight edges and 1 in maximally bundled edges. The recommended value is 0.85.

**Edge layouts**

Similarly to node layouts, there are two different categories of edge layouts: (1) flat and (2) hierarchical.
Straight and Spline are flat edge layouts that do not take into account the node hierarchy, whereas edges in the edge layout Bundling are guided by the node hierarchy.

The following edge layouts are available:

* **None** If selected, edges are not drawn at all.
* **Straight** Edges are drawn on the shortest path between the game objects they connect as a straight line.
* **Spline** Edges are drawn on the shortest path between the game objects they connect as a simple spline.
* **Bundling** Edges are hierarchically bundled. An edge between two nodes, A and B, are drawn along multiple control points with respect to their node hierarchy. The control point of an inner node is located above the center of it in the x/z plane. The y co-ordinate is chosen proportional to the inner node's level in the node hierarchy, where the root node has the highest level. The control points from node A to node B are along their ancestors in the node hierarchy up to their lowest common ancestor. The control points act like cable ties yielding the visual bundling effect of this edge layout.

## Loading and deleting a city

After configuring the appearance of the city as describe above, press the "Load" button to load a graph from disk. When the graph was loaded successfully, all available node types will be listed. Unselect those you do not want to visualize, then hit the "Draw" button. If you made any changes to the settings, you can hit the "Re-Draw" button to update the visualization. The underlying loaded graph will not be loaded again. If you want to delete the city and the loaded graph, press "Delete". All buttons are locate at the bottom of the configuration dialog.
