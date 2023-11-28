### Getting Started with Three-Flow: A Guide

Welcome to the Three-Flow library! This guide will help you get started with integrating Three-Flow into your Three.js projects to create interactive flow diagrams. Three-Flow leverages the power of Three.js to provide a robust set of classes for building, manipulating, and interacting with flow diagrams.

#### Prerequisites
- Basic understanding of Three.js
- Three.js environment set up
- Installation of the Three-Flow library

#### Setting Up Your Environment
Before you start, ensure you have Three.js installed in your project. You can include Three.js in your project via a CDN or by installing it through npm:

```bash
npm install three
```

Next, install the Three-Flow library:

```bash
npm install three-flow
```

#### Creating a Flow Diagram
1. **Initialize a Flow Diagram**
   - First, create a new instance of `FlowDiagram`. This class represents the flow diagram within your Three.js scene.

   ```javascript
   import { FlowDiagram } from 'three-flow';

   const flowDiagram = new FlowDiagram();
   scene.add(flowDiagram);
   ```

2. **Adding Nodes to the Diagram**
   - Nodes are the fundamental elements of your flow diagram. Node and edge data can be declared or downloaded in a JSON file and loaded.

```ts
const diagram: FlowDiagramParameters = {
  nodes: [
    {
      text: "1", color: 'green', y: 1,
      label: { text: "Green Center", },
      labelanchor: 'top', labeltransform: { translate: { y: -0.1 } },
    },
    {
      text: "2", color: 'red', x: 1.5,
      label: { text: "Red Right" },
    },
    {
      text: "3", color: 'gold', x: -1.5,
      label: { text: "Gold Left" },
    }
  ],
  edges: [
    { v: "1", w: "3", },
    { v: "1", w: "3", },
    { v: "2", w: "1", }
  ]
}

const flow = new FlowDiagram()
scene.add(flow);

flow.load(diagram)
```

![image](https://github.com/IRobot1/three-flow-ts/assets/25032599/c31f1f4b-428c-4b07-b4ee-8c421a347f62)

Alternatively, nodes and edges can be programmatically created using addNode and addEdge

```ts
const node4 = flow.addNode({
  text: '4', y: -0.5, color: 'blue',
  label: { text: 'Blue Square', color: 'white' }
})
flow.addEdge({ v: node4.name, w: '1' })
```
![image](https://github.com/IRobot1/three-flow-ts/assets/25032599/6e9fe656-4c49-4dae-9dcd-52977c01aade)

3. **Interactive Features**
   - To add interactive features like dragging, resizing, and scaling nodes, use the `FlowInteraction` class.

   ```javascript
   import { FlowInteraction } from 'three-flow';

   const flowInteraction = new FlowInteraction(flowDiagram, renderer, camera);
   ```

#### Rendering the Diagram
- Integrate the flow diagram into your Three.js rendering loop.

#### Advanced Features
- **Customizing Node Appearance**: Leverage the `FlowNode` class to customize nodes with different shapes, colors, and sizes.
- **Dynamic Interaction**: Utilize `FlowInteraction` to handle user interactions dynamically.
- **Event Handling**: Listen to events like `FlowEventType.NODE_ADDED` or `FlowEventType.NODE_REMOVED` for custom logic.

#### Example Project
Create a simple flow diagram with two nodes and one connecting edge:

```javascript
// Setup Three.js scene, camera, and renderer
// ...

// Initialize the flow diagram
const flowDiagram = new FlowDiagram();
scene.add(flowDiagram);

// Add nodes
const node1 = new FlowNode(flowDiagram, { id: 'node1', color: 'red' });
const node2 = new FlowNode(flowDiagram, { id: 'node2', color: 'green' });
flowDiagram.addNode(node1);
flowDiagram.addNode(node2);

// Connect nodes with an edge
const edge = new FlowEdge(flowDiagram, { id: 'edge1', from: 'node1', to: 'node2' });
flowDiagram.addEdge(edge);

// Add interaction
const flowInteraction = new FlowInteraction(flowDiagram, renderer, camera);
```

#### Next Steps
- Explore the Three-Flow API for more advanced features and customization options.
- Check the examples and documentation for more complex use cases and patterns.

#### Support and Contributions
- For issues, feature requests, or contributions, please use the GitHub issue tracker associated with the Three-Flow repository.

Get creative and start building your interactive flow diagrams with Three-Flow!

