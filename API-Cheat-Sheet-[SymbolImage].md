> *Manipulates the image symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains the drawing context.

**Return**

Returns the new `SymbolImage` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolImage();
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
let symbol = new Carem.SymbolImage();
layer.Add(symbol);

// Print the drawing context
console.log(symbol.context);
```
#### `image`
Holds the image of the image symbol.

The below example show you how to access the `image` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolImage();

// Print the image
console.log(symbol.image);
```
***
#### `iData`
Holds the pixel data of the image.

The below example show you how to access the pixel data.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolImage();

// Print the pixel of image
console.log(symbol.iData);
```
***
### Methods
#### `SetFilter`
Sets the filter for the image.

**Parameter**
* `filter:Carem.Filter` - The filter type. Required
* `arguments:list` - The aggrements of the filter.

**Return**

Returns the `SymbolImage` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolImage();

// Sets filter
symbol.SetFilter(Carem.Filter.GrayScale);
```
***
#### `SetStrokeImage`
Sets stroke color with image pattern.

**Parameters**
* `asset:object` - The asset wanted to set stroke image. Required
* `mode:constant` - The looping mode. Required

**Return**

Retuns the `SymbolImage` instance.

**The `mode` constants**

* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal only.
* `CAREM_REPEAT_Y` - Loop for vertical only.
* `CAREM_NO_REPEAT` - No-loop is used.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolImage();

// Set stroke image
symbol.SetStrokeImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `SetStrokeShape`
Sets the stroke shape for image symbol.

**Parameters**
* `lineJoin:constant` - The type of join between the lines. Required
* `width:number` - The thick of the border. Required

**Return**

Returns the `SymbolImage` instance.

**The `lineJoin` constants**

* `CAREM_LINE_JOIN_DEFAULT = 'miter'`
* `CAREM_LINE_JOIN_BEVEL = 'bevel'`
* `CAREM_LINE_JOIN_ROUND = 'round'`

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolImage();

// Sets the stroke shape
symbol.SetStrokeShape(CAREM_LINE_JOIN_ROUND, 5);
```
***
#### `SetStrokeWidth`
Sets the width of the stroke.

**Parameter**
* `value:number` - The thick of the border. Required

**Return**

Returns the `SymbolImage` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolImage();

// Sets the width of the stroke
symbol.SetStrokeWidth(10);
```
***
#### `Draw`
Draws the symbol to drawing context.

**Parameter**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of the layer.
* `layerY:number` - The y-coordinate position of the layer.

**Return**

Returns the void value.