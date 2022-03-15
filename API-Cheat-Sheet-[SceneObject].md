> *Manages the scene data of the element.*

|This is the explaination about what happens inside the engine. It's not use directly in developing a game.         |
|--------------|

This class extended by: 

[SymbolArc](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolArc%5D), 
[SymbolCircle](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolCircle%5D), 
[SymbolLine](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolLine%5D), 
[SymbolOval](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolOval%5D), 
[SymbolPolygon](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolPolygon%5D), 
[SymbolRect](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolRect%5D), 
[SymbolRoundRect](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolRoundRect%5D), 
[SymbolShape](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolShape%5D), 
[SymbolImage](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolImage%5D), 
[SymbolText](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSymbolText%5D), 
[Button](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BButton%5D), 
[StaticSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BStaticSprite%5D), 
[AnimeSprite](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BAnimeSprite%5D), 
[Scoller](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BScroller%5D), 
[Particle](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BParticle%5D), 
and 
[Tile](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BTile%5D).

**Parameter**
* `context:CanvasRenderingContext2D` - The drawing context of canvas. Required

**Return**

Returns the new `SceneObject` instance.

***
### Properties
#### `context`
Holds the drawing context.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the context
console.log(rect.context);
```
***
#### `x`
Holds the x-coordinate position of drawing object.

The below example show you how to access x-coordinate position of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print x-coordinate position
console.log(rect.x);
```
***
#### `y`
Holds the y-coordinate position of drawing object.

The below example show you how to access y-coordinate position of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print y-coordinate position
console.log(rect.y);
```
***
#### `orginNode`
Holds the orgin position of drawing object.

The below example show you how to access the orgin position.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the orgin position
console.log(rect.orginNode);
```
***
#### `angle`
Holds the angle of drawing object.

The below example show you how to access the angle of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the angle of rect
console.log(rect.angle);
```
***
#### `width`
Holds the width of drawing object.

The below example show you how to access the width of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the width of rect
console.log(rect.width);
```
***
#### `height`
Holds the height of drawing object.

The below example show you how to access the height of the drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the height of rect
console.log(rect.height);
```
***
#### `scaleX`
Holds the x-scale ratio of drawing object.

The below example show you how to access the x-scale ratio of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the scale ratio
console.log(rect.scaleX);
```
#### `scaleY`
Holds the y-scale ratio of drawing object.

The below example show you how to access the y-scale ratio of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print scale ratio
console.log(rect.scaleY);
```
***
#### `layer`
Holds the order of drawings.

The below example show you how to access the order of drawing.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the order
console.log(rect.layer);
```
***
#### `group`
Holds the group of drawing object.

The below example show you how to access the group of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the group of rect
console.log(rect.group);
```
***
#### `visible`
Specifies the visible of drawing object.

The below example show you how to access the visible of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the visible of rect
console.log(rect.visible);
```
#### `enable`
Specifies the drawing object whether it is enable or not.

The below example show you how to access `enable` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the enable
console.log(rect.enable);
```
***
#### `hScaleMode`
Holds the status of scale in horizontal.

The below example show you how to access `hScaleMode` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the horizontal scale status
console.log(rect.hScaleMode);
```
***
#### `hitPointX`
Holds the x-coordinate position of the hitpoint.

The below example show you how to access the x-coordinate position of the hitpoint.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the hitpoint
console.log(rect.hitPointX);
```
***
#### `hitPointY`
Holds the y-coordinate position of the hitpoint.

The below example show you how to access the y-coordinate position of the hitpoint.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the hitpoint
console.log(rect.hitPointY);
```
***
#### `hitPointCallback`
Hold the callback function called when over the hitpoint.

The below example show you how to access the hitpoint callback.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the callback of hitpoint
console.log(rect.hitPointCallback);
```
***
### Methods
#### `GetOrginNode`
Retrieves the orgin node of drawing object.

**Parameter**
* Has no parameter.

**Return**

Return the `object` present orgin node.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the orgin node
console.log(rect.GetOrginNode());
```
***
#### `GetOrginNodeX`
Retrieves the x-coordinate position of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the x-coordinate position.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print x-coordinate position of orgin.
console.log(rect.GetOrginNodeX());
```
***
#### `GetOrginNodeY`
Retrieves the y-coordinate position of node orgin.

**Parameter**
* Has no parameter.

**Return**

Returns the y-coordinate position of the orgin node.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the orgin node
console.log(rect.GetOrginNodeY());
```
***
#### `SetOrgin`
Sets orgin-node for the position of drawing object.

**Parameter**
* `x:number` - The x-coordinate position of the orgin-node. Required
* `y:number` - The y-coordinate position of the orgin-node. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Set the orgin-node.
rect.SetOrgin(10, 10);
```
***
#### `ResetOrgin`
Reset the position of the orgin-node to default setting.

**Parameter**
* Has no parameter.

**Return**

Returns the number value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Set the orgin-node
rect.SetOrgin(10, 10);

// Reset the orgin-node
rect.ResetOrgin();

// Print the orgin-node
console.log(rect.orginNode);
```
***
#### `GetPosition`
Retrieves the position of the drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the object present the position of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the position
console.log(rect.GetPosition());
```
***
#### `GetPositionX`
Retrieves the x-coordinate position of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number present x-coordinate position of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print x-coordinate position
console.log(rect.GetPositionX());
```
***
#### `GetPositionY`
Retrieves the y-coordinate position of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number present y-coordinate position of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the y-coordinate position
console.log(rect.GetPositionY());
```
***
#### `SetPosition`
Sets the position of drawing object.

**Parameters**
* `x:number` - The x-coordinate position. Required
* `y:number` - The y-coordinate position. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets position of rect
rect.SetPosition(10, 10);
```
***
#### `SetPositionX`
Sets the x-coordinate position for drawing object.

**Parameter**
* `value:number` - The x-coordinate position. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets the x-coordinate position
rect.SetPositionX(10);
```
***
#### `SetPositionY`
Sets the y-coordinate position for drawing object.

**Parameter**
* `value:number` - The y-coordinate position. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets the y-coordinate position
rect.SetPositionY(10);
```
***
#### `AddPosition`
Adds the offset into the position of drawing object.

**Parameters**
* `x:number` - The x-offset want to add. Required
* `y:number` - The y-offset want to add. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Adds the position of rect
rect.AddPosition(-1, 2);
```
***
#### `AddPositionX`
Adds the x-offset into the position of drawing object.

**Parameter**
* `value:number` - The x-offset wanted to add. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Adds x-offset to position
rect.AddPositionX(-1);
```
***
#### `AddPositionY`
Adds the y-offset into the position of drawing object.

**Parameter**
* `value:number` - The y-offset wanted to add. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Adds the y-offset to position
rect.AddPositionY(2);
```
***
#### `GetSize`
Retrieves the size of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the object present the size of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the size of rect
console.log(rect.GetSize());
```
***
#### `GetWidth`
Retrieves the width of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the width of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the width of rect
console.log(rect.GetWidth());
```
***
#### `GetHeight`
Retrieves the height of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the height of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the height of rect
console.log(rect.GetHeight());
```
***
#### `SetSize`
Sets the size of drawing object.

**Parameters**
* `width:number` - The width of size. Required
* `height:number` - The height of size. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets the size of rect
rect.SetSize(100, 50);
```
***
#### `SetWidth`
Sets the width of drawing object.

**Parameter**
* `value:number` - The desired width of the size. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolSect();

// Sets width of rect
rect.SetWidth(100);
```
***
#### `SetHeight`
Sets the height of drawing object.

**Parameter**
* `value:number` - The desired height of size. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets the height of rect
rect.SetHeight(50);
```
***
#### `GetRotate`
Retrieves the angle of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the angle of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the angle of rect
console.log(rect.GetRotate());
```
***
#### `SetRotate`
Sets the angle of drawing object.

**Parameter**
* `angle:number` - The desired angle need to set. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets the angle of rect
rect.SetRotate(45);
```
***
#### `GetScale`
Retrieves the scale ratio of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the ratio of scaling.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the scale ratio
console.log(rect.GetScale());
```
***
#### `GetScaleX`
Retrieves the x-scale ratio of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number is present the x-scale ratio of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print the x-scale ratio
console.log(rect.GetScaleX());
```
***
#### `GetScaleY`
Retrieves the y-scale ratio of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the number is present the y-scale ratio of drawing object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Print y-scale ratio
console.log(rect.GetScaleY());
```
***
#### `SetScale`
Sets scale ratio for drawing object.

**Parameters**
* `scaleX:number` - The x-scale ratio. Required
* `scaleY:number` - The y-scale ratio. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets scale ratio
rect.SetScale(0.5, 0.5);
```
***
#### `SetScaleX`
Sets the x-scale ratio for drawing object.

**Parameter**
* `value:number` - The x-scale ratio. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Set the x-scale
rect.SetScaleX(0.5);
```
***
#### `SetScaleY`
Sets the y-scale ratio for drawing object.

**Parameter**
* `value:number` - The y-scale ratio. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Set the y-scale
rect.SetScaleY(0.5);
```
***
#### `Flip`
Used to flip the drawing object.

**Parameter**
* `mode:constant` - The mode of flipping. Optional

**The `mode` constant**
* `CAREM_FLIP_HORIZONTAL` - The horizontal flip.
* `CAREM_FLIP_VERTICAL` - The vertical flip.

If the constant isn't defined, the drawing object flip with both of horizontal and vertical.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Flip the rect
rect.flip(CAREM_FLIP_VERTICAL);
```
***
#### `HorizontalFlip`
Flips the drawing object in horizontal.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Flips the rect with horizontal
rect.HorizontalFlip();
```
***
#### `VerticalFlip`
Flips the drawing object in vertical.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Flip the rect
rect.VerticalFlip();
```
***
#### `SetFlip`
Flips the drawing object.

**Parameter**
* `mode:constant` - The mode of flip, horizontal or vertical flip. Optional

The `SetFlip` method used to flip once with horizontal flip or vertical flip.

**Return**

Returns the `SceneObject` instance.

**The `mode` constants**
* `CAREM_FLIP_HORIZONTAL` - Horizontal flip mode.
* `CAREM_FLIP_VERTICAL` - Vertical flip mode.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Sets the flip
rect.SetFlip(CAREM_FLIP_VERTICAL);
```
***
#### `SetHorizontalFlip`
Flips the drawing object in horizontal.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Flips the rect
rect.SetHorizontalFlip();
```
***
#### `SetVerticalFlip`
Flips the drawing object in vertical.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Flips the rect
rect.SetVerticalFlip();
```
***
#### `ResetFlip`
Reset flip mode.

**Parameter**
* `mode:constant` - The flip mode. Required

**The `mode` constant**
* `CAREM_FLIP_HORIZONTAL` - Horizontal flip mode.
* `CAREM_FLIP_VERTICAL` - Vertical flip mode.

If you skip the mode parametter, it's reset both of horizontal and vertical mode.

**Return**

Return the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Reset the flip mode.
rect.ResetFlip();
```
***
#### `ResetBothFlip`
Reset the flip mode.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Reset the flip mode
rect.ResetBothFlip();
```
***
#### `ResetHorizontalFlip`
Reset horizontal flip mode.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Reset horizontal flip mode
rect.ResetHorizontalFlip();
```
***
#### `ResetVerticalFlip`
Reset vertical flip mode.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Reset vertical flip
rect.ResetVerticalFlip();
```
***
#### `HitPoint`
Sets the hitpoint for drawing object.

**Parameters**
* `x:number` - The x-coordinate position of hitpoint. Required
* `y:number` - The y-coordinate position of hitpoint. Required
* `callback:function` - The callback called when touch hit point. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.HitPoint(10, 10, function()
{
  console.log("Hit!");
});
```
***
#### `SetHitPointTest`
Sets hit point callback function.

**Parameter**
* `callback:function` - The callback function want to set. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.HitPoint(10, 10, function() 
{
  console.log('Hit Circle');
});

// Set the hit point callback
rect.SetHitPointTest(function() 
{
  console.log('Hit Cross');
});
```
***
#### `SetHitPoint`
Sets position of the hitpoint.

**Parameter**
* `x:number` - The x-coordinate position. Required
* `y:number` - The y-coordinate position. Required

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.HitPoint(10, 10, function() 
{
  console.log("Hit!");
});

// Sets the position of the hit point
rect.SetHitPoint(10, 10);
```
***
#### `ResetHitPoint`
Reset the hitpoint.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.HitPoint(10, 10, function() 
{
  console.log('Hit!');
});

// Reset or clear hit point
rect.ResetHitPoint();
```
***
#### `TestHitPoint`
Execute hit point with drawing object. This method is automatically executed. Don't call it directly in your code.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.
***
#### `IsHide`
Checks the drawing object whether it's hidden or not.

**Parameter**
* Has no parameter.

**Return**

Returns the `boolean` value. It's return `true` if it is hidden, otherwise.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.Hide();

// Checks it's hidden
if(rect.IsHide()) 
{
  console.log("It's hidden.");
}
```
***
#### `IsShow`
Checks the drawing object whether it's show or not.

**Parameter**
* Has no parameter.

**Return**

Returns the `boolean` value. It's return `true` if the drawing object is show, otherwise.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Checks it's show.
if(rect.IsShow()) 
{
  console.log("It's show");
}
```
***
#### `IsEnable`
Checks the drawing object whether it's enabled or not.

**Parameter**
* Has no parameter.

**Return**

Returns the `boolean` value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Checks it's enabled
if(rect.IsEnable()) 
{
  console.log("It's enable.");
}
```
***
#### `IsDisable`
Checks the drawing object whether it's disabled or not.

**Parameter**
* Has no parameter.

**Return**

Returns the `boolean` value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Checks the drawing object
if(rect.IsDisable()) 
{
  console.log("It's disabled.");
}
```
***
#### `Hide`
Hides the drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Hides drawing object
rect.Hide();
```
***
#### `Show`
Show the drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Show the rect
rect.Show();
```
***
#### `Enable`
Enable the drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Enable the rect
rect.Enable();
```
***
#### `Disable`
Disable the drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the `SceneObject` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Disable the rect
rect.Disable();
```
***
#### `UpdateScene`
Updates the scene. This method is automatically executed.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of layer.
* `layerY:number` - The y-coordinate position of layer.

**Return**

Returns the void value.