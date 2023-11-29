`ConnectorMesh` extends `Mesh` and represents the shape for a connector anchored to a node. Connectors are attachment points for edges on nodes. Its an internal class used by `FlowConnector` and not meant to be used or extended directly.

#### Constructors
- **ConnectorMesh(node: NodeConnectors, parameters: FlowConnectorParameters)**
  - **Description**: Constructs a new `ConnectorMesh` instance associated with a specific node and configured using the provided parameters.
  - **Parameters**: 
    - `node` (_NodeConnectors_): The NodeConnectors instance managing this connector.
    - `parameters` (_FlowConnectorParameters_): Configuration parameters for the connector.
  - **Example**: 
    ```javascript
    const nodeConnectors = flowConnectors.hasNode('node1');
    const connectorMesh = new ConnectorMesh(nodeConnectors, { id: 'connector1', anchor: 'left' });
    ```

#### Properties
- **index**
  - **Type**: `number`
  - **Description**: When multiple connectors are at the same location, use index to place in a specific order
- **anchor**
  - **Type**: `AnchorType`
  - **Description**: The anchor position of the connector on the node.
- **color**
  - **Type**: `ColorRepresentation`
  - **Description**: The color of the connector.
- **label**
  - **Type**: `FlowLabel | undefined`
  - **Description**: An optional label associated with the connector.
- **labeloffset**
  - **Type**: `number`
  - **Description**: The offset distance for the label from the connector.
- **transform**
  - **Type**: `FlowTransform | undefined`
  - **Description**: Transformation adjustments for position and rotation.
- **shape**
  - **Type**: `string`
  - **Description**: The shape of the connector.
- **hidden**
  - **Type**: `boolean`
  - **Description**: Determines whether the connector is hidden.
- **width**
  - **Type**: `number`
  - **Description**: The width of the connector.
- **height**
  - **Type**: `number`
  - **Description**: The height of the connector.
- **radius**
  - **Type**: `number`
  - **Description**: The radius of the connector, used when the shape is circular.
- **isFlow**
  - **Type**: `boolean`
  - **Description**: A flag indicating that this mesh is part of the flow diagram system.
