> *Manages and checks the object collision.*

**Note:** This is the explaination about what happens inside the engine. It's not use directly in developing a game.

This class is extended by:

[StaticSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BStaticSprite%5D), 
[AnimeSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BAnimeSprite%5D)

**Parameter**
* `source:Collision` - The source object used to test collision

**Return**

Returns the new `Collision` instance.
***
### Properties
#### `minX`
Holds the x-coordinate of the left-top point on the collision bound.

The below example show you how to access the `minX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.minX);
```
***
#### `minY`
Holds the y-coordinate of the left-top point on the collision bound.

The below example show you how to access the `minY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.minY);
```
***
#### `maxX`
Holds the x-coordinate of the right-bottom point on the collision bound.

The below example show you how to access the `maxX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.maxX);
```
***
#### `maxY`
Holds the y-coordinate of the right-bottom point on the collision bound.

The below example show you how to access the `maxY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.maxY);
```
***
#### `boundLeft`
Holds the number presents the left bound border.

The below example show you how to access the `boundLeft` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.boundLeft);
```
***
#### `boundTop`
Holds the number presents the top bound border.

The below example show you how to access the `boundTop` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.boundTop);
```
***
#### `boundRight`
Holds the number presents the right bound border.

The below example show you how to access the `boundRight` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.boundRight);
```
***
#### `boundBottom`
Holds the number presents the bottom bound border.

The below example show you how to access the `boundBottom` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision bound
console.log(symbol.boundBottom);
```
***
#### `centerX`
Holds the x-coordinate of the central point in the radius bounding.

The below example show you how to access the `centerX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the center point of collision radius
console.log(symbol.centerX);
```
***
#### `centerY`
Holds the y-coordinate of the central point in the radius bounding.

The below example show you how to access the `centerY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the center point of collision radius
console.log(symbol.centerY);
```
***
#### `radius`
Holds the radius of circle collision.

The below example show you how to access the `radius` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the radius of circle collision
console.log(symbol.radius);
```
***
#### `target`
Holds the array presents the list of collision sources.

The below example show you how to access the `target` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the target
console.log(symbol.target);
```
***
#### `source`
Holds the collision source of the opponent.

The below example show you how to access `source` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision source
console.log(symbol.source);
```
***
#### `collisionMode`
Holds the collision mode of the opponent source.

We have two modes.
* `CAREM_COLLISION_RECT` - Testing collision with the rectangle bound.
* `CAREM_COLLISION_RAD` - Testing collision with the circle bound.

The below example show you how to access the `collisionMode` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the collision mode
console.log(symbol.collisionMode);
```
***
### Methods
#### `SetBox`
Sets the collision bound with the rectangle box.

**Parameters**
* `x:number` - The x-coordinate of started point of the bound box. Required
* `y:number` - The y-coordinate of started point of the bound box. Required
* `width:number` - The width of the bound box. Required
* `height:number` - The height of the bound box. Required

**Return**

Returns the `Collision` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the bound box
symbol.SetBox(10, 20, 620, 460);
```
***
#### `SetRadius`
Sets the radius of bound circle.

**Parameter**
* `centerX:number` - The x-coordinate of the central point. Required
* `centerY:number` - The y-coordinate of the central point. Required
* `radius:number` - The radius of the circle. Required

**Return**

Returns the `Collision` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the radius of circle bound
symbol.SetRadius(50, 50, 30);
```
***
#### `SetCollisionMode`
Sets the mode of the collision testing.

**Parameter**
* `mode:constant` - The collision mode. Required

We have two modes.
* `CAREM_COLLISION_RECT` - Testing collision with the rectangle bound.
* `CAREM_COLLISION_RAD` - Testing collision with the circle bound.

**Return**

Returns the `Collision` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets up the collision mode
symbol.SetCollisionMode(CAREM_COLLISION_RECT);
```
***
#### `AddTarget`
Add a target to collision checklist.

**Parameters**
* `target:object` - The target will add. Required
* `callback:function` - The callback function calls when the collision occurs.

**Return**

Returns the `Collision` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol1 = new Carem.StaticSprite(asset, cropX, cropY, width, height); 
let symbol2 = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Add collision target
symbol1.AddTarget(symbol2, function() 
{
  console.log('Hit!');
});
```
***
#### `CancelCollision`
Used to remove a target from collision checklist.

**Parameter**
* `target:object` - The removed target. Required

**Return**

Returns the `Collision` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol1 = new Carem.StaticSprite(asset, cropX, cropY, width, height); 
let symbol2 = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Add collision target
symbol1.AddTarget(symbol2, function() 
{
  console.log('Hit!');
});

// Remove collision target
symbol1.CancelCollision(symbol2);
```
***
#### `Test`
Make a test for collision between opponents.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.