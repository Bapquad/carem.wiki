> *Manipulates the circle symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains drawing context.

**Return**

Returns the new `SymbolCircle` instance.

***
### Properties
#### `DOMCanvasElement`
Holds the DOM of the canvas.

The below example show you how to access the DOM element of canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolCircle();
layer.Add(symbol);

// Print the DOM
console.log(symbol.DOMCanvasElement);
```
***
#### `context`
The drawing context contained in layer.

The below example show you how to access drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolCircle();
layer.Add(symbol);

// Print the drawing context
console.log(symbol.context);
```
***
### Methods
#### `SetDistance`
Sets distance of the circle.

**Parameter**
* `value:number` - The desired distance want to set. Required

**Return**

Returns the `SymbolCircle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolCircle();

// Set the distance.
symbol.SetDistance(100);
```
***
#### `SetBackgroundImage`
Sets background image for circle symbol.

**Parameter**
* `asset:object` - The asset want to set. Required
* `mode:constant` - The looping mode. Required

**The `mode` constant**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal.
* `CAREM_REPEAT_Y` - Loop for vertical.
* `CAREM_NO_REPEAT` - No-loop is used.

**Return**

Returns the `SymbolCircle` instance.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolCircle();

// Sets background image
symbol.SetBackgroundImage(aMgr.GetAsset("Image.JPG"), CAREM_REPEAT);
```
***
#### `SetStrokeImage`
Sets the stroke color with an image.

**Parameter**
* `asset:object` - The desired asset want to set. Required
* `mode:constant` - The looping mode. Required

**The `mode` constant**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal.
* `CAREM_REPEAT_Y` - Loop for vertical.
* `CAREM_NO_REPEAT` - No-loop is used.

**Return**

Returns the `SymbolCircle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolCircle();

// Sets the stroke image
symbol.SetStrokeImage(aMgr.GetAsset("Image.JPG", CAREM_REPEAT));
```
***
#### `Draw`
Draw the circle symbol.

**Parameters**
* `ratio:number` - The zoom ratio. 
* `layerX:number` - The x-coordinate position of layer. 
* `layerY:number` - The y-coordinate position of layer. 

**Return**

Returns the void value.