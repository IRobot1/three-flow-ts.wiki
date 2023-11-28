`FlowRoute` is a specialized version of `FlowNode` designed for representing routing points in a flow diagram. 

#### Constructors
- **FlowRoute(diagram: FlowDiagram, route: FlowRouteParameters)**
  - **Description**: Constructs a new `FlowRoute` instance with a reference to the flow diagram and specific route parameters.
  - **Parameters**: 
    - `diagram` (_FlowDiagram_): The flow diagram to which this route belongs.
    - `route` (_FlowRouteParameters_): Configuration parameters for the route.
  - **Example**: 
    ```javascript
    const flowDiagram = new FlowDiagram();
    const routeParams = { id: 'route1', radius: 0.2 };
    const flowRoute = new FlowRoute(flowDiagram, routeParams);
    ```

#### Properties
- **radius**
  - **Type**: `number`
  - **Description**: The radius of the route.

#### Override Methods
- **createGeometry()**
  - **Description**: Overrides the `createGeometry` method from `FlowNode` to create a circular geometry based on the route's radius.
  - **Returns**: _BufferGeometry_
  - **Usage**:
    ```javascript
    class CustomFlowRoute extends FlowRoute {
      override createGeometry(): BufferGeometry {
        return new CustomGeometry(this.radius)
      }
    }
    // or
    node.createGeometry = (): BufferGeometry => {
      return new CustomGeometry(this.radius)
    }
    ```
