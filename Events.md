```js
export const FlowEventType = {
  DISPOSE: 'dispose',
  DRAGGED: 'dragged',
  NODE_ADDED: 'node_added',
  NODE_REMOVED: 'node_removed',
  EDGE_ADDED: 'edge_added',
  EDGE_REMOVED: 'edge_removed',
  ACTIVE_CHANGED: 'active_changed',
  WIDTH_CHANGED: 'width_changed',
  HEIGHT_CHANGED: 'height_changed',
  SCALE_CHANGED: 'scale_changed',
  DRAGGABLE_CHANGED: 'draggable_changed',
  SCALABLE_CHANGED: 'scalable_changed',
  RESIZABLE_CHANGED: 'resizable_changed',
  HIDDEN_CHANGED: 'hidden_changed',
}
```

| Event | Purpose | Data |
| -- | -- | -- |
| FlowEventType.DISPOSE | Fire when a node or edge is disposed | None |
| FlowEventType.DRAGGED | Fire when a nodes position changes |  None |
| FlowEventType.NODE_ADDED | Fired on diagram when a node is added |  node:FlowNode |
| FlowEventType.NODE_REMOVED | Fired on diagram when a node is removed |  node:FlowNode|
| FlowEventType.EDGE_ADDED | Fired on diagram when a edge is added |  edge:FlowEdge |
| FlowEventType.EDGE_REMOVED | Fired on diagram when an edge is removed |  edge:FlowEdge |
| FlowEventType.ACTIVE_CHANGED | Fired on diagram when a node is selected or deselected |  None |
| FlowEventType.WIDTH_CHANGED | Fired on node when its width is changed |  width:number |
| FlowEventType.HEIGHT_CHANGED | Fired on node when its height is changed |  height:number |
| FlowEventType.SCALE_CHANGED | Fired on node when its scale is changed |  None |
| FlowEventType.DRAGGABLE_CHANGED | Fired on node when draggable is changed |  None |
| FlowEventType.SCALABLE_CHANGED | Fired on node when scalable is changed |  None |
| FlowEventType.RESIZABLE_CHANGED | Fired on node when resizable is changed |  None |
| FlowEventType.HIDDEN_CHANGED | Fired on node or edge when hidden is changed |  None |

