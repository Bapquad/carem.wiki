> *Manipulates the button of the game scene.*

This class is extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `asset:object` - The asset used to make a button. Required
* `x:number` - The position x-coordinate of the button. Required
* `y:number` - The position y-coordinate of the button. Required
* `width:number` - The width of the button. Required
* `height:number` - The height of the button. Required
* `layer:object` - The layer contains drawing context. Required

**Return**

Returns the new `Button` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the DOM element.
console.log(button.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the drawing context.
console.log(button.context);
```
***
#### `image`
Holds the image asset of the button.

The below example show you how to access the button image.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the DOM element.
console.log(button.image);
```
***
#### `imagePositionX`
Holds the position x-coordinate of the button image.

The below example show you how to access the `imagePositionX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the DOM element.
console.log(button.imagePositionX);
```
***
#### `imagePositionY`
Holds the position y-coordinate of the button image.

The below example show you how to access the `imagePositionY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the image position.
console.log(button.imagePositionY);
```
***
#### `mouseUpCallback`
Holds the function callback calls when mouse up.

The below example show you how to access `mouseUpCallback` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the mouseup callback.
console.log(button.mouseUpCallback);
```
***
#### `mouseMoveCallback`
Holds the function callback calls when mouse move over.

The below example show you how to access the `mouseMoveCallback` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the mouseover callback.
console.log(button.mouseMoveCallback);
```
***
#### `mouseDownCallback`
Holds the function callback calls when mouse down.

The below example show you how to access `mouseDownCallback` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the mousedown callback.
console.log(button.mouseDownCallback);
```
***
### Methods
#### `SetAsset`
Sets the image asset into the button.

**Parameter**
* `asset:object` - The image asset. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets the new image asset
button.SetAsset(aMgr.GetAsset("button.jpg"));
```
***
#### `SetImagePosition`
Sets image position for the button.

**Parameter**
* `X:number` - The position x-coordinate of the image. Required
* `y:number` - The position y-coordinate of the image. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Set new position for the image
button.SetImagePosition(10, 20);
```
***
#### `SetImagePositionX`
Sets image position with x-coordinate only.

**Parameter**
* `value:number` - The position x-coordinate of the image. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets the image position
button.SetImagePositionX(10);
```
***
#### `SetImagePositionY`
Sets the image position with y-coordinate only.

**Parameter**
* `value:number` - The y-coordinate of the image position. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets the image position
button.SetImagePositionY(20);
```
***
#### `onMouseUp`
Sets the callback function calls when mouse up from button.

**Parameter**
* `callback:function` - The function callback calls when mouse up. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets the callback function for mouseup
button.onMouseUp(function() 
{
  console.log("Mouse Up");
});
```
***
#### `onMouseMove`
Sets the callback function calls when mouse move on the button.

**Parameter**
* `callback:function` - The callback function calls when mouse over. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets the mouse over event
button.onMouseMove(function() 
{
  console.log("Mouse Move");
});
```
***
#### `onMouseDown`
Sets the callback function calls when mouse down on the button.

**Parameter**
* `callback:function` - The callback function calls when mouse down. Required

**Return**

Returns the `Button` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let button = new Carem.Button(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets the mouse down event
button.onMouseDown(function() 
{
  console.log("Mouse Down");
});
```
***
#### `Draw`
Draws the button to drawing context.

**Parameter**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of the layer.
* `layerY:number` - The y-coordinate position of the layer.

**Return**

Returns the void value.