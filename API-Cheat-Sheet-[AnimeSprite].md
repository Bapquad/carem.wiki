> *Manipulates the animation for the sprites.*

This class is extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D), 
[Physics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BPhysics%5D), 
[WorldLimit](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BWorldLimit%5D), and
[Collision](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BCollision%5D)

**Parameters**
* `asset:object` - The asset used to make a sprite. Required
* `width:number` - The width of the sprite. Required
* `height:number` - The height of the sprite. Required
* `layer:object` - The layer contains drawing context. Required

**Return**

Returns the new `AnimeSprite` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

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
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the drawing context
console.log(sprite.context);
```
***
#### `image`
Holds the image of anime sprite.

The below example show you how to access the image of anime sprite.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the sprite image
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
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the sprite crop infos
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
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the sprite crop infos
console.log(sprite.cropY);
```
***
#### `currFrame`
Holds the current frame of the anime sprite.

The below example show you how to access the `currFrame` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the current frame of anime sprite
console.log(sprite.currFrame);
```
***
#### `currAction`
Holds the current action of the anime sprite.

The below example show you how to access the current action.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the current action
console.log(sprite.currAction);
```
***
#### `actions`
Holds the list of actions of the anime sprite.

The below example show you how to access the list of actions.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Print the list of actions
console.log(sprite.actions);
```
***
### Methods
#### `SetAction`
Sets current action of the anime sprite.

**Parameter**
* `index:number` - The index number of action. Required

**Return**

Returns the `AnimeSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Sets current action
sprite.SetAction(0);
```
***
#### `SetCollisionBound`
Sets the collision bound for anime sprite.

**Parameter**
* `x:number` - The x-coordinate of the started point of bounding. Required
* `y:number` - The y-coordinate of the started point of bounding. Required
* `width:number` - The width of the bounding border. Required
* `height:number` - The height of the bounding border. Required

**Return**

Returns the `AnimeSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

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

Returns the `AnimeSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite1 = new Carem.AnimeSprite(aMgr.GetAsset("img1.jpg"), 100, 50, layer);
let sprite2 = new Carem.AnimeSprite(aMgr.GetAsset("img2.jpg"), 100, 50, layer);

// Add collision target into checklist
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

Returns the `AnimeSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Set the world limit area
sprite.SetWorldLimit(10, 10, 300, 500);
```
***
#### `SetWorldLimitTest`
Sets the callback function calls when anime sprite touch the world limit border.

**Parameter**
* `callback:function` - The callback function would be called. Required

**Return**

Returns the `AnimeSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Set the world limit callback
sprite.SetWorldLimitTest(function() 
{
  console.log("Hit");
});
```
***
#### `TestWorldLimit`
Used to test the anime sprite with the world limit area.

**Parameter**
* Has no parameter.

**Return**

Returns the `AnimeSprite` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let sprite = new Carem.AnimeSprite(aMgr.GetAsset("image.jpg"), 100, 50, layer);

// Set and test the world limit
sprite.SetWorldLimitTest(function() 
{
  console.log("Hit");
});
sprite.TestWorldLimit();
```
***
#### `Draw`
Draws the anime sprite to drawing context.

**Parameter**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The position x-coordinate of the layer.
* `layerY:number` - The position y-coordinate of the layer.

**Return**

Returns the void value.