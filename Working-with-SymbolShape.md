> *This guide show how to draw a shape into the canvas.*

The shape created by using the `Carem.SymbolShape` class.
### Create new a shape symbol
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
let myShape = new Carem.SymbolShape(layer);
```
Start the shape by adding the following code into your source
```javascript
myShape.StartPoint(5, 5);
```
Next, we can add another points of the shape.
```javascript
myShape.AddPoint(100, 20, 20, 50, 100, 50);
myShape.AddPoint(30, 30, 100, -10, 20, -10);
```
You can understand the `AddPoint` method in the referrence documentation.

Next, we give the shape a stroke color.
```javascript
myShape.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
```
Then, we move the orgin point to center of the symbol
```javascript
myShape.SetOrgin(50, 20);
```
Then, we move the symbol to the central of the layer
```javascript
myShape.SetPosition(320/2, 480/2);
```
### Rendering the layout
Now, we would render the screen, let's add following code
```javascript
// Render the layer
layer.Swap();
```
The full source look like as following
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100); 

// Create new shape symbol
let myShape = new Carem.SymbolShape(layer);
myShape.StartPoint(5, 5);
myShape.AddPoint(100, 20, 20, 50, 100, 50);
myShape.AddPoint(30, 30, 100, -10, 20, -10);
myShape.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
myShape.SetOrgin(50, 20);
myShape.SetPosition(320/2, 480/2);

// Render the layer
layer.Swap();
```
Finally, we build the source and view it on your browser.

Let's type the following command on your terminal.
```
npm run build
```
And now, go to the browser, you will see that

![image](https://user-images.githubusercontent.com/9875274/155881198-5b7d4180-8e91-4ddb-912c-98e58fcfb1ba.png)

Done! we created the shape symbol. Good luck and see you at other guide.