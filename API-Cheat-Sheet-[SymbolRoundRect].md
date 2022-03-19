> *Manipulates the rounded rectangle symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains the drawing context.

**Return**

Returns the new `SymbolRect` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The bebow example show you how to access DOM element of canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolRoundRect();
layer.Add(symbol);

// Print the DOM element
console.log(symbol.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of canvas.

The below example show you how to access the drawing context of canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolRoundRect();
layer.Add(symbol);

// Print the drawing context
console.log(symbol.context);
```
***
#### `radiusLeftTop`
Holds the rounded corner radius between the left edge and top edge.

The below example show you how to access `radiusLeftTop` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Print the radius
console.log(symbol.radiusLeftTop);
```
***
#### `radiusRightTop`
Holds the rounded corner radius between the right edge and top edge.

The below example show you how to access the `radiusRightTop` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Print the radius
console.log(symbol.radiusRightTop);
```
***
#### `radiusRightBottom`
Holds the rounded corner radius between the right edge and bottom edge.

The below example show you how to access the `radiusRightBottom` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Print the radius
console.log(symbol.radiusRightBottom);
```
***
#### `radiusLeftBottom`
Holds the rounded corner radius between the left edge and bottom edge.

The below example show you how to access the `radiusLeftBottom` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Print the radius
console.log(symbol.radiusLeftBottom);
```
***
### Methods
#### `SetRoundRadius`
Sets the rounded corners radius of the round rectangle symbol.

**Parameters**
* `radiusLeftTop:number` - Radius of the left-top corner. Required
* `radiusRightTop:number` - Radius of the right-top corner. Required
* `radiusRightBottom:number` - Radius of the right-bottom corner. Required
* `radiusLeftBottom:number` - Radius of the left-bottom corner. Required

**Return**

Returns the `SymbolRoundRect` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Sets the radius of round corners
symbol.SetRoundRadius(10, 10, 10, 10);
```
***
#### `SetRound`
Sets the rounded corners radius of the round rectangle symbol.

**Parameters**
* `radiusLeftTop:number` - Radius of the left-top corner. Required
* `radiusRightTop:number` - Radius of the right-top corner. Required
* `radiusRightBottom:number` - Radius of the right-bottom corner. Required
* `radiusLeftBottom:number` - Radius of the left-bottom corner. Required

**Return**

Returns the `SymbolRoundRect` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Sets the radius of round corners
symbol.SetRound(10, 10, 10, 10);
```
***
#### `SetRadius`
Sets round radius for all of rounded corners.

**Parameter**
* `value:number` - The radius of round corners. Required

**Return**

Returns the `SymbolRoundRect` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Sets the radius of round corners
symbol.SetRadius(10);
```
***
#### `SetBackgroundImage`
Sets background image for round rectangle symbol.

**Parameters**
* `asset:object` - The asset wanted to set. Required
* `mode:constant` - The looping mode. Required

**The `mode` constants**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal.
* `CAREM_REPEAT_Y` - Loop for vertical.
* `CAREM_NO_REPEAT` - No-loop is used.

**Return**

Returns the `SymbolRoundRect` instance.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Sets background image
symbol.SetBackgroundImage(aMgr.GetAsset("Image.JPG"), CAREM_REPEAT);
```
***
#### `SetStrokeImage`
Sets stroke color with image pattern.

**Parameters**
* `asset:object` - The asset wanted to set stroke image. Required
* `mode:constant` - The looping mode. Required

**The `mode` constants**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal only.
* `CAREM_REPEAT_Y` - Loop for vertical only.
* `CAREM_NO_REPEAT` - No-loop is used.

**Return**

Retuns the `SymbolRoundRect` instance.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolRoundRect();

// Set stroke image
symbol.SetStrokeImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `Draw`
Draws the round rectangle symbol to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of the layer.
* `layerY:number` - The y-coordinate position of the layer.

**Return**

Returns the void value.