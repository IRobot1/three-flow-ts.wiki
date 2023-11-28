#### Introduction
`FlowDiagram` is designed for creating and managing flow diagrams.

#### Constructors
- **FlowDiagram(options?: FlowDiagramOptions)**
  - **Description**: Constructs a new `FlowDiagram` instance with optional configuration.
  - **Parameters**: 
    - `options` (_FlowDiagramOptions_, optional): Configuration options for the diagram.
  - **Example**: 
    ```javascript
    const diagram = new FlowDiagram({ gridsize: 10, linecolor: 0xff0000 });
    ```

#### Properties
- **nodeCount**
  - **Type**: `number`
  - **Description**: Retrieves the current count of nodes in the diagram.

- **edgeCount**
  - **Type**: `number`
  - **Description**: Retrieves the current count of edges in the diagram.

- **active**
  - **Type**: `FlowNode | undefined`
  - **Description**: Gets or sets the active node in the diagram.

- **gridsize**
  - **Type**: `number`
  - **Description**: Gets or sets the grid size of the diagram.

#### Methods
- **save(): FlowDiagramParameters**
  - **Description**: Saves the current state of the diagram.
  - **Returns**: _FlowDiagramParameters_

- **load(input: FlowDiagramParameters)**
  - **Description**: Loads a diagram from the given parameters.
  - **Parameters**: 
    - `input` (_FlowDiagramParameters_): The diagram data to load.
  - **Returns**: `void`

- **layout(label: any, filter?: (nodeId: string) => boolean)**
  - **Description**: Applies a layout to the diagram based on given parameters.
  - **Parameters**: 
    - `label` (_any_): Label information for layout.
    - `filter` (_Function_, optional): A function to filter nodes.
  - **Returns**: `void`

- **getCenter(): Vector3**
  - **Description**: Computes the center of the diagram.
  - **Returns**: _Vector3_

- **dispose()**
  - **Description**: Disposes of the diagram and its resources.
  - **Returns**: `void`

- **getFont(name: string = 'default'): Font | undefined**
  - **Description**: Retrieves a font by name.
  - **Parameters**: 
    - `name` (_string_, optional): Name of the font.
  - **Returns**: _Font | undefined_

#### Events
- **FlowEventType.ACTIVE_CHANGED**
  - **Description**: Fired when the active node changes.

- **FlowEventType.DISPOSE**
  - **Description**: Fired when the diagram is disposed.

- **FlowEventType.NODE_ADDED**
  - **Description**: Fired when a new node is added.

- **FlowEventType.NODE_REMOVED**
  - **Description**: Fired when a node is removed.

- **FlowEventType.EDGE_ADDED**
  - **Description**: Fired when a new edge is added.

- **FlowEventType.EDGE_REMOVED**
  - **Description**: Fired when an edge is removed.

