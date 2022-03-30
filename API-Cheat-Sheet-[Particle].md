> *Manipulates the particle effects.*

This class is extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameters**
* `asset:object` - The asset used to make a particle. Required
* `density:number` - The density of particles. Required
* `layer:object` - The layer contains drawing context. Required

**Return**

Returns the new `Particle` instance.
***
### Properties
#### `DOMCanvasElement`
Hold the dom of canvas element, here it's shared for particles.

The below example show you how to access this member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"));

// Add the particle of layer
layer.Add(particle);

// Print the canvas dom
console.log(particle.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the drawing context
console.log(particle.context);
```
***
#### `image`
Holds the image of particle effect.

The below example show you how to access image of particle.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the image
console.log(particle.image);
```
***
#### `density`
Holds the density of the particle. Default value is `10`.

The below example show you how to access the density of the particle.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the density
console.log(particle.density);
```
***
#### `particles`
Holds the particle elements in the particle effect.

The below example show you how to access the particle elements.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the particle elements
console.log(particle.particles);
```
***
#### `loopMode`
Holds the mode presents the how to loop the particle effect.

The below example show you how to access the mode of loop.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the mode of loop
console.log(particle.loopMode);
```
***
#### `alphaBase`
Holds the transparent level at the base time.

The below example show you how to access the `alphaBase` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the alphaBase
console.log(particle.alphaBase);
```
***
#### `alphaLife`
Holds the transparent level at the life time.

The below example show you how to access the `alphaLife` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the alphaLife
console.log(particle.alphaLife);
```
***
#### `scaleXBase`
Holds the scale value at the base time in the horizontal direction.

The below example show you how to access the `scaleXBase` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the scale at the base time
console.log(particle.scaleXBase);
```
***
#### `scaleXLife`
Holds the scale value at the life time in the horizontal direction.

The below example show you how to access the `scaleXLife` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the scale at life time
console.log(particle.scaleXLife);
```
***
#### `scaleYBase`
Holds the scale value at the base time in the vertical direction.

The below example show you how to access the `scaleYBase` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the scale
console.log(particle.scaleYBase);
```
***
#### `scaleYLife`
Holds the scale value at the life time in the vertical direction.

The below example show you how to access the `scaleYLife` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the scale
console.log(particle.scaleYLife);
```
***
#### `emittion`
Holds the particle emittion of the particle elements.

The below example show you how to access the `emittion` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the emittion
console.log(particle.emittion);
```
***
#### `rotation`
Holds the rotation of the particle elements.

The below example show you how to access the `rotation` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the rotation
console.log(particle.rotation);
```
***
#### `angularSpeed`
Hold the angular speed of particle elements.

The below example show you how to access the `angularSpeed` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the angular speed
console.log(particle.angularSpeed);
```
***
#### `positionXMin`
Holds the x-coordinate of min position of the particle elements.

The below example show you how to access `positionXMin` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the position
console.log(particle.positionXMin);
```
***
#### `positionYMin`
Holds the y-coordinate of min position of the particle elements.

The below example show you how to access the `positionYMin` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the position
console.log(particle.positionYMin);
```
***
#### `positionXMax`
Holds the x-coordinate of max position of the particle elements.

The below example show you how to access the `positionXMax` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the position
console.log(particle.positionXMax);
```
***
#### `positionYMax`
Holds the y-coordinate of max position of the particle elements.

The below example show you how to access the `positionYMax` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the position
console.log(particle.positionYMax);
```
***
#### `lifeMin`
Holds the min limit of the life time of the particle elements.

The below example show you how to access the `lifeMin` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the min limit time
console.log(particle.lifeMin);
```
***
#### `lifeMax`
Holds the max limit of the life time of the particle elements.

The below example show you how to access the `lifeMax` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the max limit time
console.log(particle.lifeMax);
```
***
#### `boundMinX`
Holds the x-coordinate of min position of the collision bound.

The below example show you how to access the `boundMinX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the collision bound
console.log(particle.boundMinX);
```
***
#### `boundMinY`
Holds the y-coordinate of min position of the collision bound.

The below example show you how to access the `boundMinY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the collision bound
console.log(particle.boundMinY);
```
***
#### `boundMaxX`
Holds the x-coordinate of max position of the collision bound.

The below example show you how to access the `boundMaxX` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the collision bound
console.log(particle.boundMaxX);
```
***
#### `boundMaxY`
Holds the y-coordinate of max position of the collision bound.

The below example show you how to access the `boundMaxY` property.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Print the collision bound
console.log(particle.boundMaxY);
```
***
### Methods
#### `SetMode`
Sets the mode of looping of the particle.

**Parameter**
* `value:constant` - The looping mode. Required

**The looping constant**
* `CAREM_LOOP_CYCLE` - Forever looping.
* `CAREM_LOOP_KILL` - Once play.

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(assetMgr.GetAsset("image.jpg"), layer);

// Sets the looping mode
particle.SetMode(CAREM_LOOP_CYCLE);
```
***
#### `SetEmittion`
Sets the emittion of the particle elements.

**Parameter**
* `value:number` - The emittion level. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(assetMgr.GetAsset("image.jpg"), layer);

// Sets the emittion
particle.SetEmittion(12);
```
***
#### `SetLifeTime`
Sets the life time of the particle elements.

**Parameters**
* `minTime:number` - The min limit time. Required
* `maxTime:number` - The max limit time. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(assetMgr.GetAsset("image.jpg"), layer);

// Sets the particle life time
particle.SetLifeTime(500, 800);
```
***
#### `SetPositionRandom`
Sets position with random value.

**Parameters**
* `minX:number` - The x-coordinate of min position. Required
* `maxX:number` - The x-coordinate of max position. Required
* `minY:number` - The y-coordinate of min position. Required
* `maxY:number` - The y-coordinate of max position. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(assetMgr.GetAsset("image.jpg"), layer);

// Set position random
particle.SetPositionRandom(200, 300, 200, 300);
```
***
#### `SetDensity`
Sets the density of the particle elements.

**Parameter**
* `value:number` - The density level. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the density
particle.SetDensity(12);
```
***
#### `SetAlphaBase`
Sets the transparent level at the base time.

**Parameter**
* `value:number` - The transparent level. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the alpha at base time
particle.SetAlphaBase(10);
```
***
#### `SetAlphaLife`
Sets the life time for the transparent.

**Parameters**
* `baseValue:number` - The transparent level at the base time. Required
* `lifeValue:number` - The life time which transparent level would be. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets transparent level at the life time
particle.SetAlphaLife(50, 0);
```
***
#### `SetScaleBase`
Sets the scale level at the base time.

**Parameter**
* `value:number` - The scale level. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the scale at base time
particle.SetScaleBase(1.2);
```
***
#### `SetScaleXBase`
Sets scale level at the base time with horizontal scaling.

**Parameter**
* `value:number` - The scale level. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the scale
particle.SetScaleXBase(1.5);
```
***
#### `SetScaleYBase`
Sets scale level at the base time with vertical scaling.

**Parameter**
* `value:number` - The scale level. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the scale
particle.SetScaleYBase(1.5);
```
#### `SetScaleLife`
Sets scale level at the life time.

**Parameters**
* `baseValue:number` - The scale level at the base time. Required
* `endValue:number` - The scale level at the life time. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the scale at the life time
particle.SetScaleLife(1.5, 1.2);
```
***
#### `SetScaleXLife`
Sets scale level at the life time with horizontal scaling.

**Parameters**
* `baseValue` - The scale level at the base time. Required
* `endValue` - The scale level at the life time. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Set the scale
particle.SetScaleXLife(0.5, 1.2);
```
***
#### `SetScaleYLife`
Sets scale level at the life time with vertical scaling.

**Parameters**
* `baseValue` - The scale level at the base time. Required
* `endValue` - The scale level at the life time. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the scale
particle.SetScaleYLife(0.5, 1.2);
```
***
#### `SetRotation`
Sets the rotation of the particle elements.

**Parameter**
* `value:number` - The angle of rotation. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the rotation
particle.SetRotation(45.0);
```
***
#### `SetAngularSpeed`
Sets the angular speed of particle rotation.

**Parameter**
* `value:number` - The angular speed of rotation. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the angular speed
particle.SetAngularSpeed(1.2);
```
***
#### `SetWorldLimit`
Sets the world limit bound for the particle elements.

**Parameters**
* `minX:number` - The x-coordinate min position of the world limit. Required
* `minY:number` - The y-coordinate min position of the world limit. Required
* `maxX:number` - The x-coordinate max position of the world limit. Required
* `maxY:number` - The y-coordinate max position of the world limit. Required

**Return**

Returns the `Particle` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let particle = new Carem.Paticle(aMgr.GetAsset("image.jpg"), layer);

// Sets the world limit
particle.SetWorldLimit(10, 20, 500, 300);
```
***
#### `GenParticle`
Generates the particle elements.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.
***
#### `Draw`
Draws the particle to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of the layer.
* `layerY:number` - The y-coordinate position of the layer.

**Return**

Returns the void value.