# Preparing a scene without animation

This page describes how to set up an ordinary code-city scene without evolution animation. If you want to animate the evolution of a city, follow the steps described [here](EvolutionAnimation).

The scene MainScene contains all the necessary objects already. You can use it as a starting point for your own scene.

## Game Objects normally required

Your scene must contain thew following game objects:
* A main camera with an instance of FlyCamera attached to it (see below).
* An instance of a CScape City prefab if you want to use CScape buildings.
* A Directional Light.
* An EventTystem.
* A UI Canvas with a text field child named "Objectname". The latter is required to show the name of a selected object.

If you want to (optional, purely for the aesthetics), you can select "Window=>Rendering=>Lighting Settings" to open the lighting settings. Click on the right dotted circle next to the field "Skybox Material" to select WispySkyboxMat.

## Prepare Main Camera

Add a component "Fly Camera (Script)" to the Main Camera of your scene. You can configure that component as you wish by way of various parameters concerning speed, acceleration, and the like. You should consider to increase the "Far" parameter of the "Clipping Planes" of the main camera (e.g., 10000) depending upon the size of your city so that the whole city can be seen from afar. 

## Add a GameObject with a SEECity or SEECityRandom component (scripts)

Add an empty GameObject to your city. Give it a meaningful name.

If you want to create a city for a graph that you can load from disk (in GXL format), add a component SEECity to the GameObject you just created. The prefix of the path where the GXL file is located can be set as "Data path prefix". There is a "Select" button next to the text field allowing you to choose a directory. The path prefix must end with a directory separator. The name of the GXL file can be entered in the text field labeled by "GXL file". If your GXL file also has a CSV file with metrics you want to import, you can specify its name in the text field labeled "CSV file". The CSV file is optional.

If you want to create a random graph instead, add a component SEECityRandom to your GameObject. You can specify the type of nodes for inner nodes and leafe nodes, the type of edges between either inner nodes or leaf nodes, the number of inner nodes and leaf nodes as well as the respective edge densities. The edge density is a value between 0 and 1 specifying the likelihood of existence of an edge between any pair of nodes. In addition to that, you can determine the names of leaf node attributes and two parameters for creating their values randomly. The two parameters are the mean and standard deviation of a normal distribution from which to draw the values randomly. These parameters allow you to control the metric values. Which of these metrics you want to visualize and how is defined in the section at the top of the inspector of this component as explained in the following.

## Graph property

You can specify the center of the graph where to place the center of the generated code city specifying the x, y, and z co-ordinates.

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
