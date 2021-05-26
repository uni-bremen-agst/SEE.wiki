# Node Decoration
## Abstract

Node decorations are implemented in the class SEE.GO.NodeDecorationController. This controller can be attached to a gameNode in order to decorate it, according to its type.

### Prerequisites

(*) The types of nodes that can be decorated are explained further down on this page.

To decorate any nodes the NodeDecorationController component needs to be added to the GameObject of the node that you wish to decorate.
When doing so, some public variables have to be set as well:
- **_Regardless of what type of node you are decorating, the variable **_NodeObject_** needs to be set to the GameObject you wish to decorate (self)_**

#### How To - Decorating "normal" Nodes
When decorating **_"normal" nodes_**, the following variables need to be set (ignore the "folded" node decoration variables):
- **_SelectedRoofType_**: determines what type of "roof" the node should be decorated with. You have a selection of 3 built-in Options in the enumerable public variable **_RoofType_**. Here you can also add more, given you implement the code for the other shapes.
- **_FloorHightPercentage_**: determines how high the lobby should be in contrast to the whole building. **_This variable is clamped, and can only be set to values between a minimum value of 0.0f (corresponding to 0%) and a maximum value of 1.0f (corresponding to 100%)_**. Setting the variable to, say 0.05f, would result in the lobby being half as high as the node.
- **_LobbySpanPercentage_**: determines how far out the lobby should span from the node. **_This variable is also clamped, and can only be set to values between 0.0f and 1.0f_**. Setting this variable to, say 0.05f, would result in the lobby spanning out from the node by a distance of half of the width of the node in every given direction (x and z according to the node's dimensions).
- **_RoofHeightPercentage_**: Works like the **_FloorHightPercentage_** variable, where it determines how high the roof should be.
- **_RoofSpanPercentage_**: Works like the **_LobbySpanPercentage_** variable and determines how far out from the node the roof should span.

#### How To - Decorating "folded" Nodes 
When decorating "folded" node objects, e.g. nodes that contain other nodes which have been hidden by one big node, the above "normal"-node-decoration-variables can be ignored and only the following variables need to be set:
- **_FoldedBlock_**: This variable is used to indicate that the node being decorated is a "folded" node, and must therefor be set to true.
- **_DecorateUsingTreemap_**: This variable can be **_optionally set to true, if one wants to decorate the node using treemaps_**, instead of using the legacy decoration mode (which only includes the first set of sub-nodes, not their children).
- **_ChildNodes - ONLY NEEDS TO BE SET IF USING LEGACY DECORATION MODE_**: A list of the nodes hidden by the folded node. 

All following variables only need to be set if using the **_treemap decoration mode_**:
-  **_SideTreemapSettings_**: Applies the given AbstractSEECity treemap settings for decorating the sides of the "folded" node. Note: the height metric of the internal nodes should be used as the width and height variable.
- **_SurfaceTreemapSettings_**: Applies the given AbstractSEECity treemat settings to the treemap drawn on top of the "folded" node. Note: the top treemap is supposed to show the hidden nodes, therefor these settings can be identical to the settings of the SEE City this "folded" node is in.
- **_TreemapGraph_**: The Graph containing the nodes hidden by the "folded" node. These are the nodes that are drawn as a treemap on all sides of the "folded" node.

#### How To - Adding Features with visual tests
This component also includes a debug mode with which new roof, lobby and decoration types may be added and tested. In order to use this mode the public **_Debug_** variable needs to be set to true. If testing the legacy decoration mode, the public variables **_TestBlockRowCount_** and **_TestBlockColumnCount_** are used to create hidden dummy-nodes and can be set to any given value. Note that setting these to 0 will not create any nodes, and you will not be able to see anything on the surface of the "folded" block.

### Decoration of "normal" Nodes
Node Decorations can be used to classify what type a node has (for instance an Interface versus a regular Class versus an Enum). This is done by adding a "roof" and "lobby" to the node's object. **_This is the default decoration type used by the NodeDecorationController_**.

### Decoration of "folded" Nodes
When decorating "folded" Nodes (see explanation above) the sides of the node show treemaps that show the height-metric of the nodes hidden by the "folded" node, while the top of the "folded" node shows a graph of the hidden nodes. This mode can be toggled by setting the **_DecorateUsingTreemap_** variable to true.
   