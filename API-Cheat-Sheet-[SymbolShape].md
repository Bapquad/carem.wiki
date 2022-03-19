> *Manipulates the shape symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains the drawing context.

**Return**

Returns the new `SymbolShape` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolShape();
layer.Add(symbol);

// Print the DOM element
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
let symbol = new Carem.SymbolShape();
layer.Add(symbol);

// Print the drawing context
console.log(symbol.context);
```
***
#### `pointArray`
Holds the list of end-points of the shape symbol.

The below example show you how to access the list of end-points.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();

// Show the array
console.log(symbol.pointArray);
```
***
#### `openShape`
Holds the first end-point.

This property is `read-only`.
***
### Methods
#### `StartShape`
Start the shape symbol with a point.

**Parameter**
* `point:object` - The start point. Required

**Return**

Returns the `SymbolShape` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();

// Start a shape with a point
symbol.StartShape({x: 20, y: 20});
```
***
#### `StartPoint`
Makes a shape with a start point.

**Parameter**
* `x:number` - The x-coordinate position of the start point. Required
* `y:number` - The y-coordinate position of the start point. Required

**Return**

Returns the `SymbolShape` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();

// Start a shape with a point
symbol.StartPoint(20, 20);
```
***
#### `PushPoint`
Push a point to list of end-points on the shape symbol.

**Parameter**
* `point:object` - The point want to push. Required

**Return**

Returns the `SymbolShape` instance.

**The `point` parameter**

The `point` used have `object` type. It's has six members:

* `x` - The x-coordinate position of the point
* `y` - The y-coordinate position of the point
* `bpX` - The x-coordinate position of the handle point on the before point.
* `bpY` - The y-coordinate position of the handle point on the before point.
* `lpX` - The x-coordinate position of the handle point on the current point.
* `lpY` - The y-coordinate position of the handle point on the current point.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();
symbol.StartShape({x: 20, y: 20});

// Push the point
symbol.PushPoint({
  x: 100, y: 20, 
  bpX: 20, bpY: 100, 
  lpX: 100, lbY: 100
});
```
***
#### `AddPoint`
Adds a point to list of end-points of the shape symbol.

**Parameters**
* `x:number` - The x-coordinate position of the added point. Required
* `y:number` - The y-coordinate position of the added point. Required
* `bpX:number` - The x-coordinate position of the handle point on the before point. Required
* `bpY:number` - The y-coordinate position of the handle point on the before point. Required
* `lpX:number` - The x-coordinate position of the handle point on the added point. Required
* `lpY:number` - The y-coordinate position of the handle point on the added point. Required

**Return**

Returns the `SymbolShape` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();
symbol.StartPoint(20, 20);

// Add a point
symbol.AddPoint(100, 20, 20, 100, 100, 100);
```
***
#### `SetBackgroundImage`
Sets background image for symbol.

**Parameters**
* `asset:object` - The asset wanted to set. Required
* `mode:constant` - The looping mode. Required

**Return**

Returns the `SymbolShape` instance.

**The `mode` constants**

* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal.
* `CAREM_REPEAT_Y` - Loop for vertical.
* `CAREM_NO_REPEAT` - No-loop is used.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();

// Sets background image
symbol.SetBackgroundImage(aMgr.GetAsset("Image.JPG"), CAREM_REPEAT);
```
***
#### `SetStrokeImage`
Sets stroke color with image pattern.

**Parameters**
* `asset:object` - The asset wanted to set stroke image. Required
* `mode:constant` - The looping mode. Required

**Return**

Retuns the `SymbolShape` instance.

**The `mode` constants**

* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal only.
* `CAREM_REPEAT_Y` - Loop for vertical only.
* `CAREM_NO_REPEAT` - No-loop is used.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolShape();

// Set stroke image
symbol.SetStrokeImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `Draw`
Draws the symbol to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of the layer.
* `layerY:number` - The y-coordinate position of the layer.

**Return**

Returns the void value.