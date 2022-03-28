> *Manipulates the background scroller in the scenes.*

This class is extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameters**
* `asset:object` - The asset used to make a scroller. Required
* `layer:object` - The layer contains drawing context. Required

**Return**

Returns the new `Scroller` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the DOM element.
console.log(scroller.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the drawing context
console.log(scroller.context);
```
***
#### `image`
Holds the image of scroller.

The below example show you how to access the image of the scroller.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the image of scroller
console.log(scroller.image);
```
***
#### `direct`
Holds the direct of the scroller.

The default value is `{x: 1, y: 1}`

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the direct
console.log(scroller.direct);
```
***
#### `scrollPositionX`
Holds the current position x-coordinate of the scroller.

The below example show you how to access the `scrollPositionX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the scroller's position
console.log(scroller.scrollPositionX);
```
***
#### `scrollPositionY`
Holds the current position y-coordinate of the scroller.

The below example show you how to access `scrollPositionY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the scroller's position
console.log(scroller.scrollPositionY);
```
***
#### `scrollVelocity`
Holds the scroll velocity of the scroller.

The below example show you how to access the `scrollVelocity` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Print the scroll velocity
console.log(scroller.scrollVelocity);
```
***
### Methods
#### `SetVelocity`
Sets the scroll velocity of the scroller.

**Parameter**
* `value:number` - The number presents the scroll velocity. Required

**Return**

Returns the Scroller instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Sets the velocity of the scroller
scroller.SetVelocity(0.5);
```
***
#### `SetDirect`
Sets the scroll direction of the scroller.

**Parameter**
* `direction:object` - The direction object. Required

**Return**

Returns the `Scroller` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let scroller = new Carem.Scroller(aMgr.GetAsset("image.jpg"), layer);

// Sets the direction of the scroller
scroller.SetDirect({x: 1, y: 0});
```
***
#### `Draw`
Draws the scroller to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The position x-coordinate of the layer.
* `layerY:number` - The position y-coordinate of the layer.

**Return**
Returns the void value.