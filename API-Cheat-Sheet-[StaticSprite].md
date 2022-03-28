> *Manipulates the static sprites.*

This class is extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D), 
[Physics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BPhysics%5D), 
[WorldLimit](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BWorldLimit%5D), and
[Collision](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BCollision%5D)

**Parameters**
* `asset:object` - The asset used to make a sprite. Required
* `x:number` - The position x-coordinate of the sprite image. Required
* `y:number` - The position y-coordinate of the sprite image. Required
* `width:number` - The width of the sprite. Required
* `height:number` - The height of the sprite. Required
* `layer:object` - The layer contains drawing context. Required

**Return**

Returns the new `StaticSprite` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the DOM element.
console.log(sprite.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the drawing context
console.log(sprite.context);
```
***
#### `image`
Holds the image of the sprite.

The below example show you how to access the image of sprite.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the sprite image.
console.log(sprite.image);
```
***
#### `cropX`
Holds the position x-coordinate of the image crop point.

The below example show you how to access the `cropX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the image crop infos
console.log(sprite.cropX);
```
***
#### `cropY`
Holds the position y-coordinate of the image crop point.

The below example show you how to access the `cropY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Print the image crop infos
console.log(sprite.cropY);
```
***
### Methods
#### `SetCollisionBound`
Sets the collision bound for static sprite.

**Parameters**
* `x:number` - The x-coordinate of the started point of bounding. Required
* `y:number` - The y-coordinate of the started point of bounding. Required
* `width:number` - The width of the bounding border. Required
* `height:number` - The height of the bounding border. Required

**Return**

Returns the `StaticSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Set the collision bound
sprite.SetCollisionBound(10, 10, 30, 50);
```
***
#### `AddCollisionTarget`
Adds the collision target into the collision checklist.

**Parameters**
* `target:object` - The target would be added into checklist. Required
* `callback:function` - The callback function calls when the collision occurs. Required

**Return**

Returns the `StaticSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite1 = new Carem.StaticSprite(aMgr.GetAsset("img1.jpg"), 20, 20, 100, 50, layer);
let sprite2 = new Carem.StaticSprite(aMgr.GetAsset("img2.jpg"), 20, 20, 100, 50, layer);

// Adds the target into checklist
sprite1.AddCollisionTarget(sprite2, function() 
{
  console.log("Hit");
});
```
***
#### `SetWorldLimit`
Sets the world limit area.

**Parameters**
* `minX:number` - The x-coordinate of the min position on the bound. Required
* `minY:number` - The y-coordinate of the min position on the bound. Required
* `maxX:number` - The x-coordinate of the max position on the bound. Required
* `maxY:number` - The y-coordinate of the max position on the bound. Required

**Return**

Returns the `StaticSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Set the world limit area
sprite.SetWorldLimit(10, 10, 300, 500);
```
***
#### `SetWorldLimitTest`
Sets the callback function calls when static sprite touch the world limit border.

**Parameter**
* `callback:function` - The callback function would be called. Required

**Return**

Returns the `StaticSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Set the world limit callback
sprite.SetWorldLimitTest(function() 
{
  console.log("Hit");
});
```
***
#### `TestWorldLimit`
Used to test the static sprite with the world limit area.

**Parameter**
* Has no parameter.

**Return**

Returns the `StaticSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.StaticSprite(aMgr.GetAsset("image.jpg"), 20, 20, 100, 50, layer);

// Sets and test the world limit
sprite.SetWorldLimitTest(function()
{
  console.log("Hit");
});
sprite.TestWorldLimit();
```
***
#### `Draw`
Draws the static sprite to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The position x-coordinate of the layer.
* `layerY:number` - The position y-coordinate of the layer.

**Return**

Returns the void value.