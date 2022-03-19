> *Manipulates the shape symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains the drawing context.

**Return**
Returns the new `SymbolShape` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of the canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolShape();
layer.Add(symbol);

// Print the DOM element
console.log(symbol.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of the canvas.

