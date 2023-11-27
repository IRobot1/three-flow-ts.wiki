The core library is made of four classes; Flow Diagram, Flow Node, Flow Edge and Flow Label.

![image](https://github.com/IRobot1/three-flow-ts/assets/25032599/ee6657e5-656f-4597-a383-22f2ad5e7cb1)

Flow Diagram extends Object3D. Think of a flow diagram as a flat plane in which shapes and lines (nodes and edges) are added.  When the position and orientation of the diagram is changed, the whole diagram is moved and rotated. In VR, this allows diagrams to be placed against a wall or put on the surface of a desk.  A scene can have many flow diagrams for different visualization needs.

Flow Node extends Mesh.  Nodes represent the shape of the data you want to visualize.  The default shape is a boring square plane.  However, its expected you want to override to show more visually pleasing shapes or models.

Flow Edge extends Mesh.  Edges represent the relationship between data.  The default shape is a simple line.  However, you can override to use and extruded shape or tube geometry.  Edges connect between centers of two nodes.

Flow Label extends Object3D.  Labels represent text that can be shown in nodes and edges.  The default uses threejs [Text Geometry](https://threejs.org/docs/index.html?q=textg#examples/en/geometries/TextGeometry). However, this requires loading a font and registering with flow diagram in order to see the text.  A better alternative is to override the default to use [Troika Three Text](https://protectwise.github.io/troika/troika-three-text/).  The examples includes an full implementation of a Troika Flow Label.  Troika labels also support showing [Google Material Icons](https://fonts.google.com/icons) by setting the label text to the name of the icon.

Flow diagram supports line and basic materials by default.  By naming materials, its possible for nodes and edges to share a single material instance.  The default can be overridden to support other material types such as Phong, Standard or Physical.

See the [Reference] section to learn more about the full capabilities of each three-flow class.