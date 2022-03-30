> *Manipulates the tiles for the scene layout.*

This class is extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D), 
[Physics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BPhysics%5D), and
[WorldLimit](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BWorldLimit%5D)

**Parameter**
* `layer:object` - The layer contains drawing context. Required

**Return**

Returns the new `Tile` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Print the DOM element
console.log(tile.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Print the drawing context
console.log(tile.context);
```
***
#### `align`
Holds the alignment mode of the tile.

**The constants of alignment**
* `CAREM_ALIGN_TOP - "TOP"`
* `CAREM_ALIGN_MIDDLE - "MIDDLE"`
* `CAREM_ALIGN_BOTTOM - "BOTTOM"`
* `CAREM_ALIGN_LEFT - "LEFT"`
* `CAREM_ALIGN_CENTER - "CENTER"`
* `CAREM_ALIGN_RIGHT - "RIGHT"`

The below example show you how to access the alignment.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Print the alignment
console.log(tile.align);
```
***
#### `order`
Holds the drawing order of the tiles.

The constants of drawing order:
* `CAREM_ORDER_LEFT - 0`
* `CAREM_ORDER_RIGHT - 1`

The below example show you how to access the drawing order.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Print the drawing order
console.log(tile.order);
```
***
#### `tiles`
Holds the list of tiles.

The below example show you how to access the list of tiles.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Print the list of tiles
console.log(tile.tiles);
```
***
### Methods
#### `AddCell`
Adds the tile cell into list of tiles.

**Parameters**
* `asset:object` - The cell asset. Required
* `x:number` - The position x-coordinate of the tile cell. Required
* `y:number` - The position y-coordinate of the tile cell. Required

**Return**

Returns the `Tile` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Adds the tile cell
tile.AddCell(aMgr.GetAsset("cell-01.jpg"), 50, 20);
```
***
#### `SetWorldLimit`
Sets world limit of the tile.

**Parameters**
* `minx:number` - The x-coordinate of the min position on the bound. Required
* `minY:number` - The y-coordinate of the min position on the bound. Required
* `maxX:number` - The x-coordinate of the max position on the bound. Required
* `maxY:number` - The y-coordinate of the max position on the bound. Required

**Return**

Returns the `Tile` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Set the world limit
tile.SetWorldLimit(10, 10, 500, 400);
```
***
#### `SetWorldLimitTest`
Sets the callback function calls when tile touch the world limit border.

**Parameter**
* `callback:function` - The callback function would be called. Required

**Return**

Returns the `Tile` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Set the world limit
tile.SetWorldLimitTest(function() 
{
  console.log("Hit");
});
```
***
#### `TestWorldLimit`
Used to test the tile with the world limit area.

**Parameter**
* Has no parameter.

**Return**

Returns the `Tile` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let tile = new Carem.Tile(layer);

// Sets and test the world limit
tile.SetWorldLimitTest(function()
{
  console.log("Hit");
});
tile.TestWorldLimit();
```
***
#### `Draw`
Draws the tile to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio. Required
* `layerX:number` - The position x-coordinate of the layer.
* `layerY:number` - The position y-coordinate of the layer.

**Return**

Returns the void value.