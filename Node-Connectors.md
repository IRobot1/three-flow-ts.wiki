`NodeConnectors` manages connectors for nodes in a flow diagram.  Its an internal class used by `FlowConnector` and not meant to be used or extended directly.

#### Constructors
- **NodeConnectors(connectors: FlowConnectors, node: FlowNode, parameters: Array<FlowConnectorParameters>)**
  - **Description**: Initializes a new instance of the `NodeConnectors` class, attaching connectors to a given node based on specified parameters.
  - **Parameters**: 
    - `connectors` (_FlowConnectors_): The FlowConnectors instance managing the node's connectors.
    - `node` (_FlowNode_): The flow node to which connectors are attached.
    - `parameters` (_Array<FlowConnectorParameters>_): An array of parameters defining the connectors.
  - **Example**: 
    ```javascript
    const flowConnectors = new FlowConnectors(flowDiagram);
    const nodeConnectors = flowConnectors.hasNode('node1');
    ```

#### Properties
- **spacing**
  - **Type**: `number`
  - **Description**: The space between connectors on the node.

#### Public Methods
- **hasConnector(id: string): ConnectorMesh | undefined**
  - **Description**: Checks if a connector with a given ID exists on the node and returns it if found.
  - **Parameters**: 
    - `id` (_string_): The ID of the connector to find.
  - **Returns**: _ConnectorMesh | undefined_
  - **Usage**:
    ```javascript
    const connector = nodeConnectors.hasConnector('connectorId');
    ```

- **addConnector(item: FlowConnectorParameters): ConnectorMesh**
  - **Description**: Adds a connector to the node based on the provided parameters.
  - **Parameters**: 
    - `item` (_FlowConnectorParameters_): Parameters defining the connector to be added.
  - **Returns**: _ConnectorMesh_
  - **Usage**:
    ```javascript
    const newConnector = nodeConnectors.addConnector({ id: 'connector2', anchor: 'right' });
    ```

- **removeConnector(connector: FlowConnectorParameters)**
  - **Description**: Removes a specified connector from the node.
  - **Parameters**: 
    - `connector` (_FlowConnectorParameters_): Parameters of the connector to be removed.
  - **Returns**: `void`
  - **Usage**:
    ```javascript
    nodeConnectors.removeConnector({ id: 'connector2' });
    ```
