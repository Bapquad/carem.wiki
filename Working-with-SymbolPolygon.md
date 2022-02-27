> *This guide show you how to draw the polygon symbol into the canvas.*

We create the polygon with `Carem.SymbolPolygon` class.

### Create new a SymbolPolygon
First, we create the new screen layout like as following
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100);
```
Next, we will create new an empty symbol by adding the below code into your script.
```javascript
let myPolygon = new Carem.SymbolPolygon(layer);
```
Then, we give the polygon number of sides, by example 6 sides
```javascript
myPolygon.SetSide(6);
```
Next, we set the symbol size by width about `100px` and height about `100px`.
```javascript
myPolygon.SetSize(100, 100);
```
Next, we give the symbol a stroke color like as following
```javascript
myPolygon.SetStrokeColor([{r:0, g:0, b:0, a:100, stop: 0}]);
```
Next, we move orgin point to central of the symbol.
```javascript
myPolygon.SetOrgin(50, 50);
```
Finally we move the symbol to central of the layout.
```javascript
myPolygon.SetPosition(320/2, 480/2);
```
### Rendering the layout
Now we render the layout by using
```javascript
// Render the layer
layer.Swap();
```
The full source looks like as following
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100); 

// Create new polygon symbol
let myPolygon = new Carem.SymbolPolygon(layer);
myPolygon.SetSide(6);
myPolygon.SetSize(100, 100);
myPolygon.SetStrokeColor([{r:0, g:0, b:0, a:100, stop: 0}]);
myPolygon.SetOrgin(50, 50);
myPolygon.SetPosition(320/2, 480/2);

// Render the layer
layer.Swap();
```
Let's buiid the source by using
```
npm run build
```
And now goto your browser and view the result.

![image](https://user-images.githubusercontent.com/9875274/155879261-06735e6c-b993-4cb1-ac7a-539cb15cae96.png)

Done! We created the polygon symbol. Good luck and see you at the other guide.
