> *Manipulates the world limit of the scene.*

**Note:** This is the explaination about what happens inside the engine. It's not use directly in developing a game.

This class is extended by:

[StaticSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BStaticSprite%5D), 
[AnimeSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BAnimeSprite%5D),
[Tile](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BTile%5D)

**Parameter**
* `scene:SceneObject` - The scene object of an oppenent.

**Return**

Returns the new `WorldLimit` instance.

***
### Properties
#### `sceneObject`
Holds the SceneObject instance of items, player and opponents.

The below example show you how to access the `sceneObject` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the scene object
console.log(symbol.sceneObject);
```
***
#### `boundMinX`
Holds the x-coordinate of the left-top position of the bounding border.

The below example show you how to access the `boundMinX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the bound
console.log(symbol.boundMinX);
```
***
#### `boundMinY`
Holds the y-coordinate of the left-top position of the bounding border.

The below example show you how to access the `boundMinY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the bound
console.log(symbol.boundMinY);
```
***
#### `boundMaxX`
Holds the x-coordinate of the right-bottom position of the bounding border.

The below example show you how to access the `boundMaxX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the bound
console.log(symbol.boundMaxX);
```
***
#### `boundMaxY`
Holds the y-coordinate of the right-bottom position of the bounding border.

The below example show you how to access the `boundMaxY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the bound
console.log(symbol.boundMaxY);
```
***
#### `mode`
Holds the mode of the testing for the world limit.

The `mode` property has many constants:
* `CAREM_LIMIT_OFF` - 0
* `CAREM_LIMIT_NULL` - 1
* `CAREM_LIMIT_CLAMP` - 2
* `CAREM_LIMIT_BOUNCE` - 3
* `CAREM_LIMIT_STICKY` - 4
* `CAREM_LIMIT_KILL` - 5
* `CAREM_LIMIT_LEFT` - 6
* `CAREM_LIMIT_TOP` - 7
* `CAREM_LIMIT_RIGHT` - 8
* `CAREM_LIMIT_BOTTOM` - 9

The default constants of the mode property is `CAREM_LIMIT_OFF`.

The below example show you how to access the `mode` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the mode of testing
console.log(symbol.mode);
```
***
#### `testCallback`
Holds the callback function calls when opponent collision the world limit.

The below example show you how to access the `testCallback` propery.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the callback function of testing
console.log(symbol.testCallback);
```
***
### Methods
#### `SetMode`
Used to set the testing mode how to test the opponent collision the world limit.

**Parameter**
* `mode:constant` - The mode of testing. Required

**The `mode` constants**
* `CAREM_LIMIT_OFF` - 0
* `CAREM_LIMIT_NULL` - 1
* `CAREM_LIMIT_CLAMP` - 2
* `CAREM_LIMIT_BOUNCE` - 3
* `CAREM_LIMIT_STICKY` - 4
* `CAREM_LIMIT_KILL` - 5
* `CAREM_LIMIT_LEFT` - 6
* `CAREM_LIMIT_TOP` - 7
* `CAREM_LIMIT_RIGHT` - 8
* `CAREM_LIMIT_BOTTOM` - 9

**Return**

Returns the `WorldLimit` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the testing mode
symbol.SetMode(CAREM_LIMIT_CLAMP);
```
***
#### `SetBound`
Sets the bound border of the world limit.

**Parameters**
* `minX:number` - The x-coordinate of the left-top bound border. Required
* `minY:number` - The y-coordinate of the left-top bound border. Required
* `maxX:number` - The x-coordinate of the right-bottom bound border. Required
* `maxY:number` - The y-coordinate of the right-bottom bound border. Required

**Return**

Returns the `WorldLimit` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the bound
symbol.SetBound(20, 20, 620, 480);
```
***
#### `SetCallback`
Sets the callback function calls when opponent collision the world limit border.

**Parameter**
* `callback:function` - The callback function of testing. Required

**Return**

Returns the `WorldLimit` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the callback function
symbol.SetCallback(function() 
{
  console.log('Hit worldlimit!');
});
```
***
#### `TestLimit`
Makes a test for the opponent with world limit.

**Parameter**
* Has no parameter.

**Return**

Returns the `WorldLimit` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Test worldlimit
symbol.TestLimit();
```