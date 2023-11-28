The core library is made of five classes; Flow Diagram, Flow Node, Flow Edge, Flow Route and Flow Label.

![image](https://github.com/IRobot1/three-flow-ts/assets/25032599/ee6657e5-656f-4597-a383-22f2ad5e7cb1)

Flow Diagram extends Object3D. Think of a flow diagram as a flat plane in which shapes and lines (nodes and edges) are added.  When the position and orientation of the diagram is changed, the whole diagram is moved and rotated. In VR, this allows diagrams to be placed against a wall or put on the surface of a desk.  A scene can have many flow diagrams for different visualization needs.

Flow Node extends Mesh.  Nodes represent the shape of the data you want to visualize.  The default shape is a boring square plane.  However, its expected you want to override to show more visually pleasing shapes or models. 

Flow Edge extends Mesh.  Edges represent the relationship between data.  The default shape is a simple line.  However, you can override to use an extruded shape or tube geometry.  Edges connect between centers of two nodes.  Four line styles are supported for edges; straight, offset, spline and split (or step).

Flow Route extends Mesh.  Instead of having multiple edges converge behind a node, its sometimes better to visualize this common point outside of the node.  Routes allow multiple edges to meet at a single point for cleaner visualization.  See Blender or Unreal Engine for examples.

Flow Label extends Object3D.  Labels represent text that can be shown in nodes and edges.  The default uses threejs [Text Geometry](https://threejs.org/docs/index.html?q=textg#examples/en/geometries/TextGeometry). However, this requires loading a font and registering with flow diagram in order to see the text.  A better alternative is to override the default to use [Troika Three Text](https://protectwise.github.io/troika/troika-three-text/).  The examples includes an full implementation of a Troika Flow Label.  Troika labels also support showing [Google Material Icons](https://fonts.google.com/icons) by setting the label text to the name of the icon.

Flow diagram supports line and basic materials by default.  By naming materials, its possible for nodes and edges to share a single material instance.  The default can be overridden to support other material types such as Phong, Standard or Physical.

## Saving and Loading
Flow diagrams support reading and writing node and edge parameters to and from a JavaScript object.  This object can be saved to a JSON file.  JSON files containing node and edge data can be downloaded from a server and loaded into a flow diagram.  See the [loader.ts](https://github.com/IRobot1/three-flow-ts/blob/master/src/examples/loader.ts) example in the repo for how to do this.

## Connectors
Connectors are an extension within the core library. Connectors provide a way for nodes to define specific anchor locations around the boundary of the shape where edges should connect.  By default four anchor locations (left, right, top and bottom) are supported. Using an index allows multiple connectors at each anchor location to be spaced apart.

![image](https://github.com/IRobot1/three-flow-ts/assets/25032599/85b4dd06-2161-42c4-b186-d4a2a90421df)

A Connector extends Mesh.  Connectors can have any shape, size and color.  A connector supports an optional label that is either to its left or right.  Connectors move correctly when a nodes width or height changes.  Each connector supports a transform to adjust the position or rotation.  Finally, connectors can be hidden to avoid visual clutter.

![image](https://github.com/IRobot1/three-flow-ts/assets/25032599/fd2f5cc0-6281-4966-b53e-ed8cf95f19f0)


## Interaction
Interaction is an extension to the core library. By default, Flow Diagrams are non-interactive. Adding the Flow Interaction class allows nodes to support dragging, resizing and scaling.  Each of these properties can be enabled or disabled globally on the diagram or on an individual node basis.  When a node is moved, any connected edges are automatically updated.  When resizing or scaling the position and number of the handles can be overridden.  The shape, material and size of the handles can also be customized.

Once interaction is added, you can customize a node to listen for the clicked event to perform an action.

## Layout
Layout is another extension to the core library.  Manually positioning nodes in a diagram can be tedious.  Flow diagram supports an option to plugin a custom layout engine.  The repo provides an [example implementation](https://github.com/IRobot1/three-flow-ts/blob/master/src/examples/dagre-layout.ts) using [Dagre](https://github.com/dagrejs/dagre/wiki) to create directed graph layout.  Dagre is one of the layout libraries used for [Mermaid](https://mermaid.js.org/intro/) diagrams.  [Cytoscape](https://js.cytoscape.org/) is another possibility for a layout plugin.

## Reference
See the [Reference](https://github.com/IRobot1/three-flow-ts/wiki/Reference) section to learn more about the full capabilities of each three-flow class.
