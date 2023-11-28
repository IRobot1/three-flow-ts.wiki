`FlowConnectors` handles the creation, addition, and removal of connectors for nodes.

#### Constructors
- **FlowConnectors(diagram: FlowDiagram)**
  - **Description**: Listens for nodes to be added to the diagram.
  - **Parameters**: 
    - `diagram` (_FlowDiagram_): The flow diagram to which these connectors belong.
  - **Example**: 
    ```javascript
    const flowDiagram = new FlowDiagram();
    const flowConnectors = new FlowConnectors(flowDiagram);
    ```

#### Public Methods
- **hasNode(id: string): NodeConnectors | undefined**
  - **Description**: Checks if the specified node has connectors and returns them if available.
  - **Parameters**: 
    - `id` (_string_): The ID of the node.
  - **Returns**: _NodeConnectors | undefined_
  - **Usage**:
    ```javascript
    const nodeConnectors = flowConnectors.hasNode('node1');
    ```

- **addConnectors(node: FlowNode, connectors: Array<FlowConnectorParameters>)**
  - **Description**: Adds connectors to a specified node.
  - **Parameters**: 
    - `node` (_FlowNode_): The node to which connectors are to be added.
    - `connectors` (_Array<FlowConnectorParameters>_): An array of connector parameters.
  - **Returns**: `void`
  - **Usage**:
    ```javascript
    flowConnectors.addConnectors(flowNode, [{id: 'connector1', radius: 0.05}]);
    ```

- **removeConnectors(node: FlowNode, connectors: Array<FlowConnectorParameters>)**
  - **Description**: Removes specified connectors from a node.
  - **Parameters**: 
    - `node` (_FlowNode_): The node from which connectors are to be removed.
    - `connectors` (_Array<FlowConnectorParameters>_): An array of connector parameters to remove.
  - **Returns**: `void`
  - **Usage**:
    ```javascript
    flowConnectors.removeConnectors(flowNode, [{id: 'connector1'}]);
    ```

#### Override Methods
- **createGeometry(parameters: FlowConnectorParameters): BufferGeometry**
  - **Description**: Creates geometry for a connector. Can be overridden to customize the connector's shape.
  - **Parameters**: 
    - `parameters` (_FlowConnectorParameters_): Parameters for creating the connector geometry.
  - **Returns**: _BufferGeometry_
  - **Usage**:
    ```javascript
    class CustomFlowConnectors extends FlowConnectors {
      override createGeometry(parameters: FlowConnectorParameters): BufferGeometry {
        return new CustomGeometry(parameters.radius)
      }
    }
    // or
    flowConnectors.createGeometry = (parameters: FlowConnectorParameters): BufferGeometry => {
      return new CircleGeometry(parameters.radius)
    }
    ```

#### Internal Classes
[Node Connectors](https://github.com/IRobot1/three-flow-ts/wiki/Node-Connectors)

[Connector Mesh](https://github.com/IRobot1/three-flow-ts/wiki/Connector-Mesh)