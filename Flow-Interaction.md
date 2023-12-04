`FlowInteraction` adds node interaction like dragging, scaling, and resizing within a flow diagram 

#### Constructors
- **FlowInteraction(flow: FlowDiagram, renderer: WebGLRenderer, camera: Camera)**
  - **Description**: Listens for nodes being added and removed from the diagram to add interaction support
  - **Parameters**: 
    - `flow` (_FlowDiagram_): The flow diagram to be interacted with.
    - `renderer` (_WebGLRenderer_): The WebGL renderer used in the diagram.
    - `camera` (_Camera_): The camera used in the diagram.
  - **Example**: 
    ```javascript
    const flowDiagram = new FlowDiagram();
    const flowInteraction = new FlowInteraction(flowDiagram, webGLRenderer, camera);
    ```
#### Properties
- **draggable**
  - **Type**: `boolean`
  - **Description**: Enable or disables draggable for all nodes in the diagram
- **selectable**
  - **Type**: `boolean`
  - **Description**: Enable or disables selectable for all nodes in the diagram
- **resizable**
  - **Type**: `boolean`
  - **Description**: Enable or disables resizable for all nodes in the diagram
- **scalable**
  - **Type**: `boolean`
  - **Description**: Enable or disables scalable for all nodes in the diagram

#### Public Methods
- **dispose()**
  - **Description**: Cleans up and disposes of resources used by `FlowInteraction`.
  - **Returns**: `void`
  - **Usage**:
    ```javascript
    flowInteraction.dispose();
    ```

#### Events
- **FlowEventType.NODE_ADDED**
  - **Description**: Fired when a new node is added.

- **FlowEventType.NODE_SELECTED**
  - **Description**: Fired when user clicks on a node, then later off a node.

- **FlowEventType.NODE_REMOVED**
  - **Description**: Fired when a node is removed.

- **FlowEventType.DRAGGABLE_CHANGED**
  - **Description**: Fired when draggable is changed.

- **FlowEventType.RESIZABLE_CHANGED**
  - **Description**: Fired when resizable is changed.

- **FlowEventType.SELECTABLE_CHANGED**
  - **Description**: Fired when selectable is changed.

- **FlowEventType.SCALABLE_CHANGED**
  - **Description**: Fired when scalable is changed.

- **FlowEventType.DISPOSE**
  - **Description**: Fired when flow interaction is disposed.
