> *This guide show you how to work with layer in CaremJS.*

Layer contains drawing objects like as shapes, texts, images and sprites. In the CaremJS, layer created by `Carem.Layer` class. Layer isn't contain drawing objects only, but render the drawing objects also.

### Create a new layer
For creating the new layer, let's use following code
```javascript
/** file: ./src/app.js */
import {Carem} from '@bapquad/carem'

let layer = new Carem.Layer("canvasID");
```
The `"canvasID"` is the id of canvas tag in your html file. The layer need a canvas for rendering the drawing layout.

After created the new layer, you can set it a background color like as following
```javascript
layer.SetBackground(0, 0, 255, 100);
```
Setting a background is optional, whatever your requirement.
### Add an element
When you have a layer, you can add an element into it by using
```javascript
layer.Add(text);
```
### Retrives the list of elements
With layer filled by adding elements, you can check it's childrens.
```javascript
let childs = layer.GetChilds();
console.log(childs.length);
```
### Remove an element
You can remove any elements from rendering right in runtime.
```javascript
layer.remove(text);
```
### Rendering a layer
You can render your layout by using
```javascript
layer.Swap();
```
Any element included into layer will displayed when swap the layer.
### Clear the drawing
Layer has a feature allow you clear the result of rendering.
```javascript
layer.Clear();
```