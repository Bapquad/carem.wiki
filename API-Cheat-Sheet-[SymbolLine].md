> *Manipulates the line symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains drawing context.

**Return**

Returns the new `SymbolLine` instance.

***
### Properties
#### `DOMCanvasElement`
The DOM element of the canvas.

The below example show you how to access the DOM element of canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolLine();
layer.Add(symbol);

// Print the DOM element
console.log(symbol.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the layer.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolLine();
layer.Add(symbol);

// Print drawing context
console.log(symbol.context);
```
***
#### `pointArray`
Holds an array contains the start point and the end point of the line.

The below example show you how to access the `pointArray` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();

// Print the array of points
console.log(symbol.pointArray);
```
***
### Methods
#### `PushPoint`
Push a point to list of points.

**Parameter**
* `point:object` - The point want to push. Required

**Return**

Returns the `SymbolLine` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let point = {x:50, y:50};
let symbol = new Carem.SymbolLine();

// Push a point
symbol.PushPoint(point);
```
***
#### `SetStartPoint`
Sets the start point of the line.

**Parameters**
* `x:number` - The x-coordinate position of the start point. Required
* `y:number` - The y-coordinate position of the start point. Required

**Return**

Returns the `SymbolLine` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();

// Sets the start point of the line
symbol.SetStartPoint(50, 50);
```
***
#### `SetEndPoint`
Sets the end point of the line.

**Parameters**
* `x:number` - The x-coordinate position of the end point. Required
* `y:number` - The y-coordinate position of the end point. Required

**Return**

Returns the `SymbolLine` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();

// Set end point of the line
symbol.SetEndPoint(100, 50);
```
***
#### `SetStrokeImage`
Sets stroke color with an image.

**Parameter**
* `asset:object` - The asset want to set. Required
* `mode:constant` - The looping mode. Required

**The `mode` constants**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal.
* `CAREM_REPEAT_Y` - Loop for vertical.
* `CAREM_NO_REPEAT` - No-loop is used.

**Return**

Returns the `SymbolLine` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();

// Set stroke image.
symbol.SetStrokeImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `Draw`
Draw the line symbol.

**Parameter**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of the layer.
* `layerY:number` - The y-coordinate position of the layer.

**Return**

Returns the void value.