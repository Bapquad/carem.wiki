> *Makes physical laws for the game.*

**Note:** This is the explaination about what happens inside the engine. It's not use directly in developing a game.

This class is extended by:

[StaticSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BStaticSprite%5D), 
[AnimeSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BAnimeSprite%5D),
[Tile](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BTile%5D)

**Parameter**
* `scene:SceneObject` - The scene object of an opponent.

**Return**

Returns the new `Physics` instance.
***
### Properties
#### `sceneObject`
Holds the `SceneObject` instance of items, player and opponents.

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
#### `velocityX`
Holds the velocity on the horizontal direction.

The below example show you how to access the velocity on the horizontal direction.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the linear velocity
console.log(symbol.velocityX);
```
***
#### `velocityY`
Holds the velocity on the vertical direction.

The below example show you how to access the velocity on the vertical direction.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the linear velocity
console.log(symbol.velocityY);
```
***
#### `angleVelocity`
Holds the velocity of rotation an opponent.

The below example show you how to access the velocity of rotation.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the velocity of rotation
console.log(symbol.angleVelocity);
```
***
#### `constantForceX`
Holds the constant of the force with horizontal direction.

The below example show you how to access the `constantForceX` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the constant of force
console.log(symbol.constantForceX);
```
***
#### `constantForceY`
Holds the constant of the force with vertical direction.

The below example show you how to access the `constantForceY` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the constant of force
console.log(symbol.constantForceY);
```
***
#### `gravity`
Holds the gravity of an opponent.

The below example show you how to access the gravity.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the gravity
console.log(symbol.gravity);
```
***
#### `gravityMode`
Holds the flag allow or deny using gravity with an opponent.

The below example show you how to access the `gravityMode` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Print the gravity mode
console.log(symbol.gravityMode);
```
***
### Methods
#### `EnableGravity`
Allow an opponent use the gravity.

**Parameter**
* Has no parameter.

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Enable the gravity
symbol.EnableGravity();
```
***
#### `DisableGravity`
Deny an oppenent using the gravity.

**Parameter**
* Has no parameter.

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Diable the gravity
symbol.DisableGravity();
```
***
#### `SetGravity`
Sets a gravitational constant.

**Parameter**
* `value:number` - The gravity value. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Set the gravitational for Earth
symbol.SetGravity(9.8);
```
***
#### `AddConstantForce`
Adds a constant force vector.

**Parameters**
* `x:number` - The vector x-component of the constant force. Required
* `y:number` - The vector y-component of the constant force. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Adds constant force
symbol.AddConstantForce(2, 2);
```
***
#### `AddConstantForceX`
Adds the vector x-component of constant force.

**Parameter**
* `value:number` - The vector x-component wanted to add. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Adds the constant force
symbol.AddConstantForceX(2);
```
***
#### `AddConstantForceY`
Adds the vector y-component of constant force.

**Parameter**
* `value:number` - The vector y-component wanted to add. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Adds the constant force
symbol.AddConstantForceY(2);
```
***
#### `SetConstantForce`
Sets the constant force.

**Parameters**
* `x:number` - The vector x-component of constant force. Required
* `y:number` - The vector y-component of constant force. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the constant force
symbol.SetConstantForce(5, 5);
```
***
#### `SetConstantForceX`
Sets vector x-component of constant force.

**Parameter**
* `value:number` - The vector x-component of constant force. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Set the constant force
symbol.SetConstantForceX(5);
```
***
#### `SetConstantForceY`
Sets vector y-component of constant force.

**Parameter**
* `value:number` - The vector y-component of constant force. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Set the constant force
symbol.SetConstantForceY(5);
```
***
#### `SetLinearVelocity`
Sets the velocity vector.

**Parameters**
* `x:number` - The vector x-component of the linear velocity. Required
* `y:number` - The vector y-component of the linear velocity. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the velocity
symbol.SetLinearVelocity(10, 10);
```
***
#### `SetLinearVelocityX`
Sets vector x-component of the linear velocity.

**Parameter**
* `value:number` - The vector x-component of the linear velocity. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Set the linear velocity
symbol.SetLinearVelocityX(5);
```
***
#### `SetLinearVelocityY`
Sets vector y-component of the linear velocity.

**Parameter**
* `value:number` - The vector y-component of the linear velocity. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Sets the linear velocity
symbol.SetLinearVelocityY(5);
```
***
#### `SetAngularVelocity`
Sets the angular velocity of an opponent.

**Parameter**
* `value:number` - The angular velocity is wanted to set. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Set the rotation velocity
symbol.SetAngularVelocity(5);
```
***
#### `ForceGravity`
Used to compute the gravity.

**Parameter**
* Has no parameter.

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Computes the gravity
symbol.ForceGravity();
```
***
#### `ForceAccum`
Used to compute the force constants.

**Parameter**
* Has no parameter.

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Compute the force contants
symbol.ForceAccum(5);
```
***
#### `LinearVelocityX`
Used to compute the velocity with horizontal direction.

**Parameter**
* `value:number` - The vector x-component of the linear velocity. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Computes the horizontal velocity
symbol.LinearVelocityX(5);
```
***
#### `LinearVelocityY`
Used to compute the velocity by vertical direction.

**Parameter**
* `value:number` - The vector y-component of linear velocity. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Computes the vertical velocity
symbol.LinearVelocityY(5);
```
***
#### `AngularVelocity`
Used to compute the angular velocity.

**Parameter**
* `value:number` - The angular velocity constant is wanted to compute. Required

**Return**

Returns the `Physics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let asset = aMgr.GetAsset("image.jpg"); 
let cropX = 20; 
let cropY = 20; 
let width = 100; 
let height = 50; 
let symbol = new Carem.StaticSprite(asset, cropX, cropY, width, height); 

// Computes the angular velocity
symbol.AngularVelocity(5);
```