> *Contains data elements and methods of manipulating layer data.*

Layers in CaremJS help developers manage game resources in layer, That is mean the layer contains and displays the images, animations, and particle effects.

**Parameters**
* `canvasID:string` - The ID of canvas tag. Required

**Return**

Returns the the `Layer` instance.

**Example**

How to use this constructor of layer like as following example.

```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_2d");

// Print the layer instance
console.log(layer);
```

### Properties
#### `DOMElement`
Holds the DOM element of the canvas tag.

Each the layer in carem provided a dom element, it is canvas object layer where in.

You can access to `DOMElement` like as following example.

**Example**
```javascript
import {Carem} from '@bapquad/carem'

let layer = new Carem.Layer("canvas-id");
console.log(layer.DOMElement);
```
***
#### `context`
Used to store the drawing context element of canvas.

It is the drawing context of the canvas, the drawing context can access like as following example.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas-id");
console.log(layer.context);
```
***
#### `ratio`
Used to store the element data of the zoom ratio of the layer in the canvas.

You can access the `ratio` property like as following example.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas-id");
console.log(layer.ratio);
```
***
#### `childList`
Used to store the graphics elements of the canvas in the layer.

You can access the graphics elements like as following example.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas-id");
console.log(layer.childList);
```
***
#### `buttonList`
Used to store the list of buttons in the layer.

You can access to the list of buttons like as following example.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas-id");
console.log(layer.buttonList);
```
***
### Methods
#### `GetChild`
Retrieves the list of graphics elements in the layer.

**Parameter**
* Has no parameter.

**Return**

Return the array contains the graphics elements.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let elements = layer.GetChilds();

// Print the list of elements
console.log(elements);
```
***
#### `GetButtons`
Retrieves the list of buttons of the layer.

**Parameter**
* Has no parameter.

**Return**

Returns an array presents the list of buttons in layer.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let buttons = layer.GetButtons();

// Ptint the list of buttons.
console.log(buttons);
```
***
#### `GetElement`
Retrieves the DOM element of the canvas where layer created with.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element of the canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let dom = layer.GetElement();

// Print the DOM element.
console.log(dom);
```
***
#### `GetDOM`
Retrieves the DOM element of the canvas where layer created with.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element of the canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let dom = layer.GetDOM();

// Print the DOM element.
console.log(dom);
```
***
#### `GetContext`
Retrieves the drawing context of the canvas.

**Parameter**
* Has no parameter.

**Return**

Returns the drawing context object of the canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let ctx = layer.GetContext(); 

// Print the drawing context.
console.log(ctx);
```
***
#### `SetWidth`
Set the width of the canvas.

**Parameter**
* `value:number` - The value of the canvas width. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetWidth(320);

let width = layer.GetWidth();

// Print the with of canvas.
console.log(width);
```
***
#### `SetHeight`
Set the height of the canvas.

**Parameter**
* `value:number` - The value of the canvas height. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetHeight(240);

let height = layer.GetHeight();

// Print the height of canvas.
console.log(height);
```
***
#### `SetSize`
Set the size of the canvas.

**Parameter**
* `width:number` - The canvas width. Required
* `height:number` - The canvas height. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetSize(320, 240);

let w = layer.GetWidth();
let h = layer.GetHeight(); 

// Print the size of canvas.
console.log("size: " + x "px; " + y +"px");
```
***
#### `GetWidth`
Retrieves the width of the canvas.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the width of the canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetWidth(320);

let width = layer.GetWidth();

// Print the width of canvas.
console.log(width);
```
***
#### `GetHeight`
Retrieves the height of the canvas.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the height of canvas.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetHeight(240); 

let height = layer.GetHeight();

// Print the height of canvas.
console.log(height);
```
***
#### `SetPositionX`
Set the position according to horizontal of canvas.

**Parameter**
* `value:number` - The x-position of layer. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetPositionX(10); 

let x = layer.GetPositionX();

// Print the x-position
console.log(x);
```
***
#### `SetPositionY`
Set the position according to vertical canvas.

**Parameter**
* `value:number` - The y-position of the layer. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetPostionY(10);

let y = layer.GetPositionY();

// Print the y-position of layer.
console.log(y);
```
***
#### `SetPosition`
Set the position of the layer in the canvas.

**Parameters**
* `x:number` - The x-position of the layer. Required
* `y:number` - The y-position of the layer. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetPosition(10, 10);

let x = layer.GetPositionX();
let y = layer.GetPositionY();

// Print the position of layer.
consosle.log("position: (" + x + "px, " + y + "px)");
```
***
#### `AddPositionX`
Add the x-position of the layer.

**Parameter**
* `value:number` - Amount changes x-position of layer. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let x1 = layer.GetPositionX();
layer.AddPositionX(1);
let x2 = layer.GetPositionX(); 

// Print the change of x-position.
console.log("Before: " + x1 + "px - After: " + x2 + "px");
```
***
#### `AddPositionY`
Add the y-position of the layer.

**Parameter**
* `value:number` - Amount changes y-position of layer. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let y1 = layer.GetPositionY();
layer.AddPositionY(1);
let y2 = layer.GetPositionY();

// Print the change of y-position
console.log("Before: " + y1 + "px - After: " + y2 + "px");
```
#### `AddPosition`
Add more position of the layer.

**Parameters**
* `x:number` - The added x-position. Required
* `y:number` - The added y-position. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let x1 = layer.GetPositionX();
let y1 = layer.GetPositionY();
layer.AddPosition(1, 1);
let x2 = layer.GetPositionX();
let y2 = layer.GetPositionY();

// Print the change of layer.
console.log("Before: (" + x1 + "px, " + y1 + "px) - After: (" + x2 + "px, " + y2 + "px)");
```
***
#### `GetPositionX`
Retrieves the x-position of the layer.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the x-position of the layer.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetPositionX(1);
let x = layer.GetPositionX();

// Print the x-position of layer.
console.log(x);
```
***
#### `GetPositionY`
Retrieves the y-position of the layer.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the y-position of the layer.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetPositionY(10);
let y = layer.GetPositionY();

// Print the y-position of layer.
console.log(y);
```
***
#### `SetClearColor`
Set the background for the layer.

**Parameters**
* `red:number` - The value of red channel. Limit from `0.0` to `255.0`. Required
* `green:number` - The value of green channel. Limit from `0.0` to `255.0`. Required
* `blue:number` - The value of blue channel. Limit from  `0.0` to `255.0`. Required
* `alpha:number` - The value of alpha channel. Limit from `0.0` to `100.0`. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetClearColor(0.0, 0.0, 255.0, 100.0);
```
***
#### `SetBackGround`
Set the background for the layer.

**Parameters**
* `red:number` - The value of red channel. Limit from `0.0` to `255.0`. Required
* `green:number` - The value of green channel. Limit from `0.0` to `255.0`. Required
* `blue:number` - The value of blue channel. Limit from  `0.0` to `255.0`. Required
* `alpha:number` - The value of alpha channel. Limit from `0.0` to `100.0`. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.SetBackGround(0.0, 0.0, 255.0, 100.0);
```
***
#### `Add`
Add more an element.to layer.

**Parameter**
* `el:any` - The element wanted to add. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let text = new Carem.SymbolText();
let layer = new Carem.Layer("canvas_id");
layer.Add(text);
let childs = layer.GetChilds();

// Print number of elements
console.log(childs.length);
```
***
#### `AddChild`
Add more an element.to layer.

**Parameter**
* `el:any` - The element wanted to add. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let text = new Carem.SymbolText();
let layer = new Carem.Layer("canvas_id");
layer.AddChild(text);
let childs = layer.GetChilds();

// Print number of elements
console.log(childs.length);
```
***
#### `AddButton`
Add more a button to the layer.

**Parameter**
* `button:Carem.Button` - The button wanted to add. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let button = new Carem.Button("image.png", 0, 0, 120, 30);
let layer = new Carem.Layer("canvas_id");
layer.AddButton(button);
let childs = layer.GetChilds(); 

// Print the number of elements.
console.log(childs.length);
```
***
#### `Remove`
Remove an element from the layer.

**Parameter**
* `el:object` - The element wanted to remove. Required

**Return**

Returns the `Layer` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let button = new Carem.Button("image.png", 10, 10, 120, 30);
let layer = new Carem.Layer("canvas_id");
layer.Add(button);
let n1 = layer.GetChilds().length;
layer.Remove(button);
let n2 = layer.GetChilds().length;

// Print the number of child
console.log("When added: " + n1 + " elements, and when removed: " + n2 + " elements");
```
***
#### `Clear`
Clear the drawing context of the layer.

**Parameter**
* Has no parameter.

**Return**

Returns the void.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.Clear();
```
***
#### `Fill`
Fill the background of the layer.

**Parameter**
* Has no parameter.

**Return**

Returns the void.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
layer.Fill();
```
***
#### `Zoom`
Zoom the layer.

**Parameter**
* `ratio:number` - The zoom ratio. Required

**Return**

Returns the void.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");

// Zoom the layer to 200%
layer.zoom(200);
```
***
#### `Swap`
Used to render the graphics elements on drawing context of the layer.

**Parameter**
* Has no parameter.

**Return**

Returns the void.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let text = new Carem.SymbolText();
layer.Add(text);

// Render the layer.
layer.Swap();
```
***
#### `addEventListener`
Add more an event listener to layer.

**Parameters**
* `eventType:string` - The event type want to listener. Required
* `callback:function` - The callback fires on event occurs. Required
* `capture:boolean` - Indicating whether events of this type will be dispatched before being dispatched with any event target.

**Return**

Returns the void.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

function clickEventHandle() 
{
  event.preventDefault();
  console.log("You clicked me!");
}

let layer = new Carem.Layer("canvas_id");
layer.addEventListener("click", clickEventHandle, false);
```