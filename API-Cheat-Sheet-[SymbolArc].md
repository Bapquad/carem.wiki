> *Manipulates the arc symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains drawing context.

**Return**

Returns the new `SymbolArc` instance.

***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element of canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolArc();
layer.Add(symbol);

// Print the DOM
console.log(symbol.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolArc();
layer.Add(symbol);

// Print the drawing context
console.log(symbol.context);
```
***
#### `sliceAngleFrom`
Holds the begin angle of slicing.

The below example show you how to access the begin angle.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Print the begin angle
console.log(rect.sliceAngleFrom);
```
***
#### `sliceAngleTo`
Holds the end angle of slicing.

The below example show you how to access the end angle.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Print the end angle
console.log(symbol.sliceAngleTo);
```
***
#### `sliceAngleFromDraw`
Holds the begin angle of slicing for drawing.

The below example show you how to access the begin angle.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Print begin angle of drawing
console.log(symbol.sliceAngleFromDraw);
```
***
#### `sliceAngleToDraw`
Holds the end angle of slicing for drawing.

The below example show you how to access the end angle for drawing.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Print end angle
console.log(symbol.sliceAngleToDraw);
```
***
### Methods
#### `SetCircleSlice`
Sets the angles of the slice.

**Parameters**
* `startAngle:number` - The begin angle of slicing. Required
* `endAngle:number` - The end angle of slicing. Required

**Return**

Returns the `SymbolArc` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();
symbol.SetSize(64, 64);

// Set the angles
symbol.SetCircleSlice(45.0, 90.0);
```
***
#### `SetSlice`
Sets the angles of slicing.

**Parameters**
* `startAngle:number` - The start angle of slicing. Required
* `endStart:number` - The end angle of slicing. Required

**Return**

Returns the `SymbolArc` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Sets the angles for slicing
symbol.SetSlice(45.0, 90.0);
```
***
#### `SetBackgroundImage`
Sets the background image for the arc symbol.

**Parameters**
* `asset:object` - The asset want to make background image. Required
* `mode:constant` - The looping mode. Required

**Return**

Returns the `SymbolArc` instance.

**The `mode` instance**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal only.
* `CAREM_REPEAT_Y` - Loop for vertical only.
* `CAREM_NO_REPEAT` - No-loop is used.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Set background image
symbol.SetBackgroundImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `SetStrokeImage`
Sets stroke color with image pattern.

**Parameters**
* `asset:object` - The asset want to set stroke image. Required
* `mode:constant` - The looping mode. Required

**Return**

Returns the `SymbolArc` instance.

**The `mode` constants**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal only.
* `CAREM_REPEAT_Y` - Loop for vertical only.
* `CAREM_NO_REPEAT` - No-loop is used.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Set stroke image
symbol.SetStrokeImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `SetStrokeShape`
Sets the stroke shape.

**Parameters**
* `lineJoin:constant` - The type of join between lines. Required
* `width:number` - The thick of the lines. Required

**Return**

Returns the `SymbolArc` instance.

**The `lineJoin` constant**
* `CAREM_LINE_JOIN_DEFAULT = 'miter'`
* `CAREM_LINE_JOIN_BEVEL = 'bevel'`
* `CAREM_LINE_JOIN_ROUND = 'round'`

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolArc();

// Set stroke shape
symbol.SetStrokeShape(CAREM_LINE_JOIN_ROUND, 5);
```
***
#### `Draw`
Draw the arc symbol into drawing content.

**Parameters**
* `ratio:number` - The zoom ratio. 
* `layerX:number` - The x-coordinate position of layer. 
* `layerY:number` - The y-coordinate position of layer. 

**Return**

Returns the void value.