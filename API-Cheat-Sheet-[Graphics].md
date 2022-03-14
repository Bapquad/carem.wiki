> *Manipulates the graphics data of the element.*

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
* `context:CanvasRenderingContext2D` - drawing context of canvas. Required

**Return**

Returns the new Graphics instance.
***
### Properties
#### `context`
Holds the drawing context of the canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();

// Print the drawing context
console.log(symbol.context);
```
***
#### `fillStyle`
Holds the color fill style.

We has three styles for filling such as solid color, gradient color, or pattern.

The below example show you how to access fill style.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the fill style
console.log(symbol.fillStyle);
```
***
#### `patternFill`
Holds the pattern of drawing.

The below example show you how to access the fill pattern.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the pattern
console.log(symbol.patternFill);
```
***
#### `gradientFill`
Holds the color gradient.

This is the explaination about what happens inside the engine. It's not use in developing a game.

The below example show you how to access the `gradientFill` member.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);

// Print the gradient
console.log(graphics.gradientFill);
```
***
#### `patternStroke`
Holds the pattern of the stroke.

The below example show you how to access patternStroke member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the pattern of stroke
console.log(symbol.patternStroke);
```
***
#### `strokeStyle`
Holds the stroke style.

We have three styles such as solid color, gradient color, and pattern.

The below example show you how to access the `strokeStyle` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the style of stroke
console.log(symbol.strokeStyle);
```
***
#### `strokeWidth`
Holds the width of the stroke.

The below example show you how to access `strokeWidth` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();
symbol.strokeWidth = 5;

// Print the width of stroke
console.log(symbol.strokeWidth);
```
***
#### `shadowColor`
Holds the shadow color of drawing element.

The below example show you how to access `shadowColor` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the shadow color
console.log(symbol.shadowColor);
```
***
#### `shadowBlur`
Holds the blur amount of the shadow.

The below example show you how to access `shadowBlur` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the blur of shadow
console.log(symbol.shadowBlur);
```
***
#### `shadowOffsetX`
Holds the offset-x of the shadow.

The below example show you how to access `shadowOffsetX` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the offset-x of shadow
console.log(symbol.shadowOffsetX);
```
***
#### `shadowOffsetY`
Holds the offset-y of the shadow.

The below example show you how to access `shadowOffsetY` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the offset-y of shadow
console.log(symbol.shadowOffsetY);
```
***
#### `lineCap`
Holds the style of the end caps for a line.

We have 3 constants present three styles of the end cap for a line.

* `CAREM_LINE_CAP_DEFAULT = "buff"`
* `CAREM_LINE_CAP_ROUND = "round"`
* `CAREM_LINE_CAP_SQUARE = "square"`

The below example show you how to access the `lineCap` member.

**Example**
```javascript
import {Carem, CAREM_LINE_CAP_ROUND} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();
symbol.lineCap = CAREM_LINE_CAP_ROUND;

// Print the style
console.log(symbol.lineCap);
```
***
#### `lineJoin`
Holds the type of corner created, when two lines meet.

The below example show you how to access `lineJoin` member.

**Example**
```javascript
import {Carem, CAREM_LINE_JOIN_BEVEL} from '@bapquad/carem';

let symbol = new Carem.SymbolLine();
symbol.lineJoin = CAREM_LINE_JOIN_BEVEL;

// Print the type of join
console.log(symbol.lineJoin);
```
***
#### `alpha`
Holds the alpha of the object.

The alpha has limit from `0.0` to `1.0`. `0.0` is complete transparent, and `1.0` is complete opaque.

The below example show you how to access `alpha` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();
symbol.alpha = 0.5;

// Print the alpha
console.log(symbol.alpha);
```
***
#### `composite`
Holds sets the type of compositing operation to apply when drawing new shapes.

We have some constants present type of compositing operation.

* `CAREM_GLOBAL_CO_SRCOVER`
* `CAREM_GLOBAL_CO_SRCATOP`
* `CAREM_GLOBAL_CO_SRCIN`
* `CAREM_GLOBAL_CO_SRCOUT`
* `CAREM_GLOBAL_CO_DESTOVER`
* `CAREM_GLOBAL_CO_DESTATOP`
* `CAREM_GLOBAL_CO_DESTIN`
* `CAREM_GLOBAL_CO_DESTOUT`
* `CAREM_GLOBAL_CO_LIGHTER`
* `CAREM_GLOBAL_CO_COPY`
* `CAREM_GLOBAL_CO_XOR`

The below example show you how to access `composite` operation.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();
symbol.composite = CAREM_GLOBAL_CO_SRCOVER;

// Print the composite operation
console.log(symbol.composite);
```
***
#### `clip`
Checks the object whether it's use clip or not.

The below example show you how to access `clip` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Print the clip result
console.log(symbol.clip);
```
***
#### `save`
Checks the drawing status whether it's use save.

The below example show you how to access the `save` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();
symbol.save = true;

// Print the symbol
console.log(symbol.save);
```
***
#### `restore`
Checks the drawing status whether it's use restore.

The below example show you how to access `restore` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();
symbol.restore = true;

// Print the restore
console.log(symbol.restore);
```
***
### Methods
#### `SetMask`
Set the drawing into mask status.

**Parameter**
* Has no parameter.

**Return**

Returns the `Graphics` instance.

The below example show you how to set mask.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let rect = new Carem.SymbolRect(layer);

// Go to the mask status
rect.SetMask();
let rRect = new Carem.SymbolRoundRect(layer);
let arc = new Carem.SymbolArc(layer);

// Go out from the mask.
arc.ReleaseMask();

// Result: 'rect' will mask for 'rRect', 'arc' will draw normal.
```
***
#### `ClearMask`
Destroys the mask status from drawing.

**Parameter**
* Has no parameter.

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let rect = new Carem.SymbolRect(layer);

// Go to mask status
rect.SetMask();

let rRect = new Carem.SymbolRoundRect(layer);
let arc = new Carem.SymbolArc(layer);

// Destroy the current mask
arc.ClearMask();

// Result: 'rect' will not mask for 'rRect', and 'arc' will draw normal.
```
***
#### `EndMask`
Escape from the current mask.

**Parameter**
* Has no parameter.

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let rect = new Carem.SymbolRect(layer);

// Go to the mask
rect.SetMask();

let rRect = new Carem.SymbolRoundRect(layer);
let arc = new Carem.SymbolArc(layer);

// Escape the current mask
arc.EndMask();

// Result: 'rect' will mask for 'rRect', 'arc' will draw normal.
```
***
#### `ReleaseMask`
Escape from the current mask.

**Parameter**
* Has no parameter.

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let rect = new Carem.SymbolRect(layer);

// Go to the mask
rect.SetMask();

let rRect = new Carem.SymbolRoundRect(layer);
let arc = new Carem.SymbolArc(layer);

// Escape the current mask
arc.ReleaseMask();

// Result: 'rect' will mask for 'rRect', 'arc' will draw normal.
```
***
#### `SetClip`
Sets the clip mode.

**Parameter**
* `value:boolean` - The boolean present the object whether it is clip or not.

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();
symbol.SetClip(true);
```
***
#### `DrawImage`
Draw an image into context.

**Parameter**
* `asset:object` - The desired image asset. Required
* `x:number` - The x-coordinate position of image. Required
* `y:number` - The y-coordinate position of image. Required

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
graphics.DrawImage(aMgr.GetAsset('images.jpg'), 10.0, 5.0);
```
***
#### `GetImageData`
Retrieves the data of image.

**Parameter**
* `data:object` - The pixel data copied from drawing context. Required

**Return**

Returns the image data.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
let data = graphics.CopyImageData(100, 100, 200, 100);
let image = graphics.GetImageData(data);

// Print the result data
console.log(image);
```
***
#### `CopyImageData`
Copy pixel data from drawing context.

**Parameter**
* `x:number` - The x-coordinate position of copied context. Required
* `y:number` - The y-coordinate position of copied context. Required
* `width:number` - The width of copied context. Required
* `height:number` - The height of copied context. Required

**Return**

Returns the pixel data.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
let data = graphics.CopyImageData(100, 100, 200, 100); 
let image = graphics.GetImageData(data);

// Print the image data
console.log(image);
```
***
#### `PasteImageData`
Paste the copied pixel data into drawing context.

**Parameter**
* `data:object` - The pixel data. Required
* `x:number` - The x-coordinate position want to paste. Default value is `0.0`
* `y:number` - The y-coordinate position want to paste. Default value is `0.0`

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
let data = graphics.CopyImageData(100, 100, 200, 100); 
graphics.PasteImageData(data);
```
***
#### `CreateBlankImage`
Create the blank image data.

**Parameter**
* `width:number` - The width of blank image. Required
* `height:number` - The height of blank image. Required

**Return**

Returns the blank image data.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
let data = graphics.CreateBlankImage(100, 100);
```
***
#### `SetComposite`
Sets the composite operation.

**Parameter**
* `operation:constant` - The composite operation constant. Required

**Return**

Returns the `Graphics` instance.

**Constant**
* `CAREM_GLOBAL_CO_SRCOVER`
* `CAREM_GLOBAL_CO_SRCATOP`
* `CAREM_GLOBAL_CO_SRCIN`
* `CAREM_GLOBAL_CO_SRCOUT`
* `CAREM_GLOBAL_CO_DESTOVER`
* `CAREM_GLOBAL_CO_DESTATOP`
* `CAREM_GLOBAL_CO_DESTIN`
* `CAREM_GLOBAL_CO_DESTOUT`
* `CAREM_GLOBAL_CO_LIGHTER`
* `CAREM_GLOBAL_CO_COPY`
* `CAREM_GLOBAL_CO_XOR`

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
graphics.SetComposite(CAREM_GLOBAL_CO_SRCATOP);
```
***
#### `SetAlpha`
Sets the alpha of the object.

**Parameter**
* `value:number` - The value of alpha. The limit from `0` to `100`. Required

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Sets the alpha of symbol
symbol.SetAlpha(50);
```
***
#### `Invisible`
Makes the object invisible.

**Parameter**
* Has no parameter.

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Make the symbol invisible
symbol.Invisible();
```
***
#### `Visible`
Makes the object visible with alpha value.

**Parameter**
* `alpha:number` - The alpha value that limit from `0` to `100`. Optional

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolRect();

// Make object visible
symbol.Visible(50);
```
***
#### `CreatePattern`
Create the pattern for fill or stroke.

**Parameters**
* `asset:object` - The asset used to create pattern. Required
* `mode:constant` - The desired mode of pattern. Optional

**Return**

Returns the pattern result.

**The `mode` constants**
* `CAREM_REPEAT` - Loop both of vertical and horizontal. Default
* `CAREM_REPEAT_X` - Loop horizontal only.
* `CAREM_REPEAT_Y` - Loop verical only.
* `CAREM_NO_REPEAT` - No-loop used.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
graphics.CreatePattern(aMgr.GetAsset('image.jpg'), CAREM_REPEAT);
```
***
#### `CreateLinearGradient`
Creates linear gradient color.

**Parameters**
* `startPoint:object` - The start point of linear gradient color. Required
* `endPoint:object` - The end point of linear gradient color. Required
* `colors:array` - The array present the list of color objects. Required

**Return**

Returns the gradient result.

**Example**
```javascript
let colors = [
  {r:255, g:255, b:255, a:0.5, stop:0},
  {r:128, g:128, b:128, a:0.5, stop:1}
];
let graphics = new Carem.Graphics(ctx);
let gradient = graphics.CreateLinearGradient({x:0,y:0}, {x:0, y:50}, colors);

// Print the gradient
console.log(gradient);
```
***
#### `CreateRadialGradient`
Creates the radial gradient color.

**Parameters**
* `startPoint:object` - The start point of radial gradient color. Required
* `endPoint:object` - The end point of the radial gradient color. Requied
* `radius:number` - The radius of gradient color. Required
* `colors:array` - The array present list of stop colors. Required

**Return**

Returns the radial gradient color result.

**Example**
```javascript
let colors = [
  {r:255, g:255, b:255, a:0.5, stop:0},
  {r:128, g:128, b:128, a:0.5, stop:1}
];
let graphics = new Carem.Graphics(ctx);
let gradient = graphics.CreateRadialGradient({x:0,y:0}, {x:0, y:50}, 10, colors);

// Print the gradient
console.log(gradient);
```
***
#### `SetBackground`
Sets background color for drawing element.

**Parameters**
* `colors:array` - Color want to fill. Required
* `startPoint:object` - The start point of gradient fill. Optional
* `endPoint:object` - The end point of gradient fill. Optional
* `radius:number` - The radius of radial gradient. Optional

**Return**

Returns the `Graphics` instance.

**Example**

*Example: Fill a radial gradient.*
```javascript
import {Carem} from '@bapquad/carem';

let gradient = [
  {r:255, g:255, b:255, a:0.5, stop:0},
  {r:128, g:128, b:128, a:0.5, stop:1}
];
let startPoint = {x:0, y:0};
let endPoint = {x:0, y:100};
let radius = 50;

let rect = new Carem.SymbolRect();
rect.SetBackground(gradient, startPoint, endPoint, radius);
```
*Example: Fill a solid color.*
```javascript
import {Carem} from '@bapquad/carem';

let color = [{r:0, g:0, b:0, a:1, stop:0}];

let rect = new Carem.SymbolRect();
rect.SetBackground(color);
```
***
#### `SetPatternFill`
Sets the pattern fill for drawing object.

**Parameters**
* `asset:object` - The asset used to use. Required
* `mode:constant` - The mode of pattern. Required

**Return**

Returns the `Graphics` instance.

**The `mode` constants**
* `CAREM_REPEAT` - Loop with both of vertical and horizontal.
* `CAREM_REPEAT_X` - Loop with horizontal only.
* `CAREM_REPEAT_Y` - Loop with vertical only.
* `CAREM_NO_REPEAT` - No-loop.

**Example**
```javascript
let symbol = new Carem.SymbolRect();
symbol.SetPatternFill(aMgr.GetAsset('image.jpg'), CAREM_REPEAT);
```
***
#### `ClearBackground`
Clear the current background.

**Parameter**
* Has no parameter.

**Return**

Return the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let colors = [
  {r:255, g:255, b:255, a:0.5, stop:0},
  {r:128, g:128, b:128, a:0.5, stop:1}
];
let startPoint = {x:0, y:0};
let endPoint = {x:0, y:100};
let radius = 50;
let rect = new Carem.Layer();
rect.SetBackground(colors, startPoint, endPoint, radius);

// Clear the background of rect
rect.ClearBackground();
```
***
#### `SetStrokeColor`
Sets the stroke color for a drawing object.

**Parameters**
* `colors:array` - The desired color want to fill for the stroke. Required
* `startPoint:object` - The start point for gradient color. Optional
* `endPoint:object` - The end point for gradient color. Optional
* `radius:number` - The radius of radial gradient color. Optional

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let colors = [
  {r:255, g:255, b:255, a:0.5, stop:0},
  {r:128, g:128, b:128, a:0.5, stop:1}
];
let startPoint = {x:0, y:0};
let endPoint = {x:0, y:100};
let radius = 50;
let rect = new Carem.SymbolRect();

// Set the stroke color
rect.SetStrokeColor(colors, startPoint, endPoint, radius);
```
***
#### `SetPatternStroke`
Sets pattern color for the stroke of drawing object.

**Parameters**
* `asset:object` - The asset want to use. Required
* `mode:constant` - The mode of pattern. Required

**Return**

Returns the `Graphics` instance.

**The `mode` constants**
* `CAREM_REPEAT` - Loop with both of vertical and horizontal.
* `CAREM_REPEAT_X` - Loop with horizontal only.
* `CAREM_REPEAT_Y` - Loop with vertical only.
* `CAREM_NO_REPEAT` - No-loop.

**Example**
```javascript
let rect = new Carem.SymbolRect();
rect.SetPatternStroke(aMgr.GetAsset('image.jpg'), CAREM_REPEAT);
```
***
#### `SetStrokeShape`
Sets the stroke shape.

**Parameters**
* `lineCap:constant` - The end cap of line. Required
* `lineJoin:constant` - The type of join between two lines. Required
* `width:number` - The thick of stroke. Required

The stroke shape is config with the end cap of line, type of join between two lines, and the width of stroke line.

**Return**

Returns the `Graphics` instance.

**The `lineCap` constants**
* `CAREM_LINE_CAP_DEFAULT = "buff"`
* `CAREM_LINE_CAP_ROUND = "round"`
* `CAREM_LINE_CAP_SQUARE = "square"`

**The `lineJoin` constants**
* `CAREM_LINE_JOIN_DEFAULT = "miter"`
* `CAREM_LINE_JOIN_BEVEL = "bevel"`
* `CAREM_LINE_JOIN_ROUND = "round"`

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.SetStrokeShape(CAREM_LINE_CAP_ROUND, CAREM_LINE_JOIN_ROUND, 5);
```
***
#### `SetStrokeCap`
Sets line cap of the stroke.

**Parameter**
* `lineCap:constant` - The line cap want to set. Required

**Return**

Returns the `Graphics` instance.

**The `lineCap` constants**
* `CAREM_LINE_CAP_DEFAULT = "buff"`
* `CAREM_LINE_CAP_ROUND = "round"`
* `CAREM_LINE_CAP_SQUARE = "square"`

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.SetStrokeCap(CAREM_LINE_CAP_ROUND);
```
***
#### `SetStrokeJoin`
Sets the type of join the lines.

**Parameter**
* `lineJoin:constant` - The type of join want to use. Required

**Return**

Returns the `Graphics` instance.

**The `lineJoin` constants**
* `CAREM_LINE_JOIN_DEFAULT = 'miter'`
* `CAREM_LINE_JOIN_BEVEL = 'bevel'`
* `CAREM_LINE_JOIN_ROUND = 'round'`

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.SetStrokeJoin(CAREM_LINE_JOIN_ROUND);
```
***
#### `SetStrokeWidth`
Sets the width of the stroke.

**Parameter**
* `width:number` - The thick of the stroke. Required

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.SetStrokeWidth(5);
```
***
#### `ClearStroke`
Clear the stroke of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();
rect.SetStrokeShape(CAREM_LINE_CAP_ROUND, CAREM_LINE_JOIN_ROUND, 5);

// Clear the stroke of rect
rect.ClearStroke();
```
***
#### `SetShadow`
Sets the shadow of the drawing object.

**Parameters**
* `color:object` - The shadow color. Required
* `offset:object` - The shadow offset. Required
* `blur:number` - The shadow blur. Required

**Return**

Returns the `Graphics` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let color = {r:128, g:128, b:128, a:0.5};
let offset = {x:12, y:12};
let blur = 10;
let rect = new Carem.SymbolRect();

// Sets the shadow
rect.SetShadow(color, offset, blur);
```
***
#### `ShowShadow`
Display or hidden the shadow.

**Parameter**
* `flag:boolean` - The boolean value. Default value is `true`.

**Return**

Returns the void value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Hide the shadow
rect.ShowShadow(false);
```
***
#### `HideShadow`
Hide the shadow of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let rect = new Carem.SymbolRect();

// Hide the shadow of rect
rect.HideShadow();
```
***
#### `ClearShadow`
Clear the shadow of drawing object.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let color = {r:128, g:128, b:128, a:0.5};
let offset = {x:12, y:12};
let blur = 10;
let rect = new Carem.SymbolRect();

// Sets the shadow
rect.SetShadow(color, offset, blur);

// Clear the shadow
rect.ClearShadow();
```
***
#### `ShadowShape`
Parsing the shadow of shape object.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
graphics.ShadowShape();
```
***
#### `ShadowText`
Parsing the shadow for text object.

**Parameter**
* `docs:array` - The list of texts. Required

**Return**

Returns the void value.

**Example**
```javascript
let docs = ["Apple", "Banana", "Coconut"];
let graphics = new Carem.Graphics(ctx);
graphics.ShadowText(docs);
```
***
#### `UpdateGraphics`
Update graphics information before rendering.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
let graphics = new Carem.Graphics(ctx);
var Draw = function()
{
    graphics.UpdateParameter();
    //... do something
};
```