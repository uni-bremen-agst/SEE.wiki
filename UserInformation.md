# Selecting the Network Configuration

When SEE is started, a dialog appears in which the network configuration can be selected.

SEE can be started in two modes:
* _Host_: Starts a server and a local client. The server manages synchronizes the different clients so that all clients have always a consistent world.
* _Client_: Starts a local client connecting to a remote server.

If one of those two options is selected, the scene is loaded and the game begins.

There must always be one server. There may be multiple clients connecting to this server.
If you want to run SEE for a single user only, you still need to start a server and local client by selecting _Host_.

If clients connect via the Internet, make sure that your server is visible and the ports are available for remote access.
The server and all clients must agree on the server address and ports.

The IPv4 address and the ports of the server can be configured under _Settings_.

* _Server IPv4 Address_: The IPv4 address of the server in the numeric format `<number>.<number>.<number>.<number>` where _<number>_ is any number between 0 and 255. SEE currently does not support names for addresses. For a local host, you can use `127.0.0.1`.
* _Server TCP Port_: The TCP port number where the server listens to incoming requests of its clients. The port must be available and open. A port number must be in the range 0..65535, although some port numbers are reserved. For more information on TCP ports, see [here](https://en.wikipedia.org/wiki/Port_(computer_networking)), for instance.
* _Server Action TCP Port_: The TCP port number where the server listens to incoming action requests of its clients. It must be different from the  _Server TCP Port_. This additional port is needed for technical reasons at presence. In the future, SEE may require only one port.
* _Voice Chat_: SEE allows players to communicate via voice chats. There are currently three options:
   1. _None_ means no voice chat system. Players cannot communicate via voice chat.
   2. _Dissonance_ is a peer-to-peer voice chat system that routes the voice signal only between this server and its clients. It our recommended choice if a voice chat should be available.
   3. _Vivox_ is a voice chat system provided by Unity. The voice signal will be routed through a Unity server. To learn more about Vivox, see [here](https://unity.com/products/vivox).

## Non-Local Networking

If you execute SEE on different machines that are connected via Internet, you might need to configure your firewall.

Always make sure, that the firewall of Windows allows the Unity Editor to start the server as follows:

- Open ``Windows Defender Firewall with Advanced Security`` (German: ``Windows Defender Firewall mit erweiterter Sicherheit``).
- Select ``Inbound Rules`` (German: ``Eingehende Regeln``).
- Find the Unity Editor (e.g. Unity 2022.3.18f1 Editor) entries (there should be two).
- Delete the entry with the red blocking symbol.
- Double-click the entry with with green tick symbol.
- Select ``Advanced`` (German: ``Erweitert``) and enable ``Domain``, ``Private`` and ``Public`` (German: ``Domäne``, ``Privat`` and ``Öffentlich``).
- Apply your settings.

If you start SEE from the Unity Editor, you might also need to set the toggle _Allow Remote Connections_ in the component _Unity Transport_ of the _NetworkManager_ game object in the _SEEStart_ scene and enter the server IP in the field _Override Bind IP (optional)_ below with the same server IP you provide in the _Address_ field.

# Configuring a code city

## Retrieving the available node metrics of a graph

A graph must have been loaded. Then list the available metrics in the loaded graph by pushing button _List Node Metrics_ in the Inspector when selecting a game object with a code city component attached to it. The node metrics will be listed in the console of the Unity editor.

## Mapping node metrics onto the lengths of the node shapes

To specify which metric determines a particular length of a shape drawn for a node, go to section _Node Types_/_Node Type_ for the respective node type and add the metric name to _Metric To Length_ list. Uniformly to Unity's co-ordinate system, the first entry specifies the x axis (width), the second entry the y axis (height), and the third entry the z axis (depth).

Alternative to a metric name, you can enter a constant float number, in which case that value will be used as a fixed length.

Note: An imported metric value as well as a constant will be clamped into the value range defined by _Minimal Block Length_ and _Maximal Block Length_. See below.

You need to specify at least three metrics for each node type. Some kinds of shapes (e.g., polygons and spiders) accept more metrics. If a node leverages fewer metrics than specified, the surplus metrics will be ignored.

The metric values of a node selected for the dimensions are transformed into Unity coordinates in a multi-step approach as follow:

1. The metrics are normalized. Currently, there are two normalizations. Given the range of values _R_ of a metric _M_ (if there is only a single graph _G_ rendered as a code city, _R_ is the set of values of _M_ for all nodes in _G_; if there is a series of graphs _G1_, _G2_, ... _Gn_ rendered as an evolution city, _R_ is the union of all values of _M_ of all nodes in any of the graphs _G1_, _G2_, ... _Gn_). Let _N_ be a node of _G_ or _G1_, _G2_, ... _Gn_, respectively. _M(N)_ denotes the value of metric _M_ for node _N_.

    a. Linear scale: _M(N) / max(R)_
    b. [Z-score](https://en.wikipedia.org/wiki/Standard_score): _(M(N) - m)/sd_ where _m_ is the mean of _R_ and _sd_ is the [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation) of _R_. The Z-score allows a more meaningful comparison among different metrics.

2. The normalized value will be clamped into the value range defined by _Minimal Block Length_ and _Maximal Block Length_

3. An automated layout algorithm will compute the node layout. All but the treemap layout will maintain the width and depth of the nodes. The treemap layout, which uses all available space, will make changes to the width and depth to best allocate the available space. Thus, in can render only a single metric. The meaning of a treemap layout lies in the area, rather than the width and depth. For this reason, the two metrics determining the width and depth are multiplied and then the square root is given to the treemap layout as the single metric. Whatever the kind of layout, the resulting layout will be eventually scaled to fit into the available space defined by the table size on which the code city is rendered.

In summary, one has to interpret the size of an object representing a node (e.g., a block or cylinder) proportionally to the original metrics and not as absolute metric values.

![Mapping node metrics onto the lengths of a shape](images/CodeCityInspectorLengths.png)

## Configuring metrics and their visualization through colors

1. Define the name of a node metric and its color range (lower, upper color and number of colors in the color range) in the _Metric To Color_ section.
2. Add the metric name to where you want to use it:
   * To use the metric to determine the color of a node type: Go to section _Node Types_/_Node Type_ for the respective node type and select the property toggle _Metric_ and add the metric name to _Color Metric_ in the subsection _Color Property_.
   * To use the metric to determine an antenna segment of a node type: Go to section _Node Types_/_Node Type_ for the respective node type and add the metric name to _Antenna Sections_ in the subsection _Antenna Settings_.

![Configuring metrics in the inspector of a code city](images/CodeCityInspector.png)

## Using the color of a node to depict its type

1. Go to section _Node Types_/_Node Type_ for the respective node type and select the property toggle _Type_ in the subsection _Color Property_.
2. Pick the _Type Color_ for the node type.
3. Toggle on/off _By Level_. If _By Level_ is set, the _Type Color_ will be varied by the level of the node in the node hierarchy of the underlying graph. This way, two nested nodes of the same node type can be distinguished visually. The color range for this variation starts at a lightened variant of _Type Color_ and ends at _Type Color_. That is, the node with the lowest level has _Type Color_ as its color. If _By Level_ is not set, all nodes of the same type have the same _Type Color_.

Note: _Level_ is not an ordinary metric. It is computed on the fly, that is, not imported from any graph provider. Neither will it be exported. This metric is the nesting level of a node in the node hierarchy. The level of a root node is 0. For all other nodes, the level is the level of its parent plus 1. This metric is not modified by the multi-step transformation described above. It is updated whenever the node hierarchy changes.

![Configuring the color of a node to depict its type in the inspector of a code city](images/CodeCityInspectorTypeColor.png)

# Configuring the node layout

Under _Nodes_/_Node Layout Settings_, you can configure the layout to determine the positions of the objects in a code city. Choose any available layout from the list _Kind_. If you select _From File_ as a layout kind, the positions will be read from a layout file. In that case, you need to specify the location of the _Layout Path_. If you choose _Balloon_ or _Circle Mapping_, the shape of node types expected to be inner nodes - should be cylinders. For the layout kinds _Evo Streets_ and _Rectangle Packing_, the shape of node types for inner nodes should be blocks. In case of the layout kind _Reflexion_, which is reserved for code citites serving the use case of architecture verification, you can specify the sublayouts: one for the architecture and one for the implementation code city. The parameter _Architecture Layout Proportion_ specific to the _Reflexion_ layout, determines how much of the available space should be reserved for the architecture code city.

![Configuring the node layout](images/NodeLayout.png)