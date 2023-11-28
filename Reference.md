# Parameters

## Label

```js
export type LabelAlignX = 'center' | 'left' | 'right'
export type LabelAlignY = 'middle' | 'top' | 'bottom'
export type LabelTextAlign = 'left' | 'right' | 'center' | 'justify'

export interface FlowLabelParameters {
  text?: string;
  isicon?: boolean // text is the name of an icon. see https://fonts.google.com/icons
  size?: number;
  color?: number | string;
  font?: string;
  padding?: number;
  alignX?: LabelAlignX
  alignY?: LabelAlignY
  hidden?: boolean
  wrapwidth?: number
  textalign?: LabelTextAlign
}
```
| Parameter | Description | Default |
| -- | -- | -- |
| text | The text to show in the label or the icon name. | blank |
| isicon | When using Troika label, set text to the name of an icon from https://fonts.google.com/icons. | false |
| size | Size of the text. | 0.1 |
| color | Hex number of color or '#rrggbb' or CSS color name. | black |
| font | When using text geometry, name of a loaded font registered with Flow Diagram | undefined |
| padding | Space around the text. | 0.1 |
| alignX | Horizontal align left, right or centered. | center |
| alignY | Vertical align top, middle or bottom.  | middle |
| hidden | When true, label is hidden (visible=false). | false |
| wrapwidth | When using Troika label, width of text before it wraps. | Infinity |
| textalign | When using Troika label, text is left, right or centered.  Use justify to space across wrapwidth. | left |

## Transform

```js
export interface FlowTransform {
  translate?: { x?: number, y?: number, z?: number }
  rotate?: { x?: number, y?: number, z?: number }
}
```
| Parameter | Description | Default |
| -- | -- | -- |
| translate | x, y and z translation |
| rotate | x, y and z rotation |

## Connector

```js
export type AnchorType = 'left' | 'right' | 'top' | 'bottom' | 'center'
export interface FlowConnectorParameters {
  id: string;
  anchor?: AnchorType; // default is left
  index?: number; // order when there are multiple
  userData?: { [key: string]: any };
  label?: FlowLabelParameters
  labeloffset?: number // default is 1.5 times size of geometry
  transform?: FlowTransform; // adjust position and rotation
  shape?: string // allow each connector to have custom shape
  color?: number | string
  radius?: number // shape radius
  width?: number  // if shape has specific width, otherwise radius*2
  height?: number // if shape has specific height, otherwise radius*2
  hidden?: boolean
}
```
| Parameter | Description | Default |
| -- | -- | -- |
| id | Unique id for the connector.  Assigned to Object3D name | Required |
| anchor | Anchor location at boundary of node shape | left |
| index | Order for multiple connectors at same anchor location | 0 |
| userData | Assigned to Object3D userData | undefined |
| label | Optional label to show next to connector | undefined |
| labeloffset | Label offset from connector shape | 1.5 | 
| transform | Optional transform connector shape | undefined |
| shape | Shape name to identify type of connector | circle |
| color | Hex number of color or '#rrggbb' or CSS color name. | black |
| radius | Radius of shape | 0.1 |
| width | Width of shape | radius*2 |
| height | Height of shape | radius*2 |
| hidden | When true, connector is hidden (visible=false). | false |

## Arrow

```js
export type ArrowStyle = 'default'

export interface FlowArrowParameters {
  width?: number;
  height?: number;
  indent?: number;

  color?: number | string;
  arrowstyle?: ArrowStyle;
  scale?: number;
}
```
| Parameter | Description | Default |
| -- | -- | -- |
| width | Width of arrow wings | 0.15 |
| height | Length of arrow | 0.3 |
| indent | Indent of arrow head | 0.05 |
| color | Hex number of color or '#rrggbb' or CSS color name. | black |
| arrowstyle | Style of arrow.  Useful when overriding | default |
| scale | Scale of mesh | 1 |

## Edge

```js
export type EdgeLineStyle = 'straight' | 'offset' | 'split' | 'spline'

export interface FlowEdgeParameters {
  from: string; // from node id
  to: string; // to node id
  id?: string;

  points?: Array<{ x: number, y: number }>  // dagre layout positions of line segments

  color?: number | string;
  linestyle?: EdgeLineStyle;
  lineoffset?: number; // offset from connector to start bending line (when linestyle is offset or spline)
  divisions?: number;
  thickness?: number;
  toarrow?: FlowArrowParameters;
  fromarrow?: FlowArrowParameters;
  userData?: { [key: string]: any };

  fromconnector?: string; // optional connector id on from node
  toconnector?: string;   // optional connector id on to node
}
```

| Parameter | Description | Default |
| -- | -- | -- |
| from | node id | Required |
| to | node id | Required |
| id | Unique id.  Assigned to Object3D name | e<total edges+1> |
| points | Dagre layout positions | undefined |
| color | Hex number of color or '#rrggbb' or CSS color name. | white |
| linestyle | Style of line | spline |
| lineoffset | When offset or spline, length of small line segment from connector | 0.2 |
| divisions | When spline, smooth straight line amount | 20 |
| thickness | For tube geometry, thickness of tube | 0.01 |
| toarrow | Optional to arrow parameters | undefined |
| fromarrow | Optional from arrow parameters | undefined |
| userData | Assigned to Object3D userData | undefined |
| fromconnector | connector id/name | undefined |
| toconnector | connector id/name | undefined |

# Classes
## Flow Diagram

## Flow Node

## Flow Edge

## Flow Route

## Flow Label

## Flow Connectors

## Flow Interaction

## Flow Layout