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

# Classes
## Flow Diagram

## Flow Node

## Flow Edge

## Flow Route

## Flow Label

## Flow Connectors

## Flow Interaction

## Flow Layout