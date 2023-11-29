# Diagram
#### Save a Diagram to a File
```js
const flowDiagram = new FlowDiagram()
scene.add(flowDiagram)

// add nodes, edges and connectors

// use Exporter class in examples to send to browser downloads
const exporter = new Exporter()
exporter.saveJSON(flow.save(), 'diagram')
```

#### Load a Diagram from a Server
Use Three.js FileLoader
```js
const flowDiagram = new FlowDiagram()
scene.add(flowDiagram)

const fileLoader = new FileLoader();
fileLoader.load(`assets/diagram.json`, (data) => {
  const diagram = <FlowDiagramParameters>JSON.parse(<string>data)

  // load diagram into scene
  flowDiagram.load(diagram)
});
```

#### Change the Diagram Snap to Grid Size
The snap to grid size is an option when the diagram is create or can be changed at runtime
```js
const flowDiagram = new FlowDiagram({ gridsize: 0.3 })
scene.add(flowDiagram)

// or change at runtime
flowDiagram.gridsize = 0
```
#### Show Snap To Grid Lines
> TODO: add plane behind diagram mesh with custom shader

#### Show Snap To Grid Dots
> TODO: add plane behind diagram mesh with custom shader

#### Customize the Materials used by Nodes or Connectors
When a node or connector needs a material, a flow diagram requests a Mesh material.  Override a flow diagram createMaterial method.  
```js
class CustomFlowDiagram extends FlowDiagram {
  override createMeshMaterial(purpose: string, color: number | string): Material {
    return new MeshStandardMaterial({ color, side: purpose == 'arrow' ? DoubleSide : FrontSide });
  }
}
const flowDiagram = new CustomFlowDiagram()
scene.add(flowDiagram)

// all meshes will now use MeshStandardMaterial
```

Another approach is override the method directly without creating a custom class.  This approach is required when hosting an example in codesandbox
```js
const flowDiagram = new FlowDiagram()
scene.add(flowDiagram)

flowDiagram.createMeshMaterial = (purpose: string, color: number | string): Material => {
  return new MeshStandardMaterial({ color, side: purpose == 'arrow' ? DoubleSide : FrontSide });
}

// all meshes will now use MeshStandardMaterial
```

#### Customize the Materials used by Edges
When an edge is rendered using a line, a flow diagram requests a line material.  To provide a custom line material, override the createLineMaterial method for your flow diagram.
```js
class CustomFlowDiagram extends FlowDiagram {
  override createLineMaterial(purpose: string, color: number | string): Material {
    return new CustomLineMaterial({ color });
  }
}
const flowDiagram = new CustomFlowDiagram()
scene.add(flowDiagram)

// all edges will now use CustomLineMaterial
```

Another approach is override the method directly without creating a custom class.  
```js
const flowDiagram = new FlowDiagram()
scene.add(flowDiagram)

flowDiagram.createLineMaterial = (purpose: string, color: number | string): Material => {
  return new CustomLineMaterial({ color });
}

// all edges will now use CustomLineMaterial
```

When an edge is rendered using geometry, override the createMeshMaterial method.

#### Share Materials 
Flow diagrams material requests include a purpose and color.  When two meshes have the same purpose and color, the material is shared.  To prevent this, override getMaterial and provide a unique purpose. 

```js
  let instance = 0
  let getMaterialOld = flow.getMaterial // original method
  flow.getMaterial = (type: FlowMaterialType, purpose: string, color: number | string): Material => {
    if (purpose == 'custom') purpose = `purpose${instance++}`
    return getMaterialOld(type, purpose, color)
  }
```
> Note that its not a good practice to create hundreds of material instances for the same color.  Try to use sharing when possible to improve render performance.

#### Add Custom Events to a Diagram
Use custom EventDispatcher types in your derived types to add custom event to a diagram

# Nodes
* Change the Size of a Node
* Change the Color of a Node
* Add more Labels to a Node
* Add a Node at Runtime
* Remove a Node at Runtime
* Prevent Movement - Fix a Nodes Position
* Prevent Resizing
* Prevent Scaling
* Hide a Node
* Rotate a Node
* Show a Model in a Node
* Customize a Nodes Appearance
* Remove a Middle Node
* Add Custom Events to a Node
* Expand and Collapse a Node
* Group Nodes Together
* Expand and Collapse a Group
* Detect Node Overlap when Dragging



# Edges
* Change the Line Style of an Edge
* Change the Color or Line Thickness
* Add an Edge at Runtime
* Remove an Edge at Runtime
* Customize an Edges Appearance
* Add a Label at Runtime
* Add Custom Events to an Edge
* Customize Edge Material
* Animate Edge Material

# Arrows
* Change the Size, Color and Shape of an Arrow
* Add Arrows at Runtime
* Remove Arrows at Runtime
* Customize Arrow Appearance

# Connectors
* Change the Size or Color of a Connector
* Add Multiple Connectors at a Location
* Add a Label to a Connector
* Add a Connector at Runtime
* Remove a Connector at Runtime
* Customize a Connectors Appearance
* Limit Number of Connected Edges
* Add Custom Events to a Connector
* Enable/Disable a Connector
#### Reuse Geometry
When nodes, edges or connectors contain the same geometry repeated hundreds of times, pre-create the geometry and return it for each

# Routes
* Change the Size or Color of a Route
* Add a Route at Runtime
* Remove a Route at Runtime
* Add Custom Events to a Route

# Interaction
* Customize Selection Area for Dragging
* Customize Resize Shape, Color and Size
* Customize Resize Handles
* Customize Scaling Shape, Color and Size
* Customize Scaling Handles
* Select a Node
* Select Multiple Nodes
* Drag Multiple Nodes
* Implement Hover Support

# Layout
* Add a Custom Layout plugin

# Templates
* Create a Flow Template
