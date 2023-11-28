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

#### Public Methods
- **dispose()**
  - **Description**: Cleans up and disposes of resources used by `FlowInteraction`.
  - **Returns**: `void`
  - **Usage**:
    ```javascript
    flowInteraction.dispose();
    ```

