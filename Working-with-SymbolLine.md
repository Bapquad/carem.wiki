> *This guide show you how to draw a line with CaremJS.*

We create a line on canvas by using `Carem.SymbolLine` class.

### Create new a SymbolLine
Let's prepare the script with a layer like as following.
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100);
```
Next, we will create new an empty symbol by adding the below code into your script.
```javascript
let myLine = new Carem.SymbolLine(layer);
```
Next, we set a start point and end point of the line like as following
```javascript
myLine.SetStartPoint(0, 0);
myLine.SetEndPoint(0, 100);
```
Next, we give our line a stroke color.
```javascript
myLine.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
```
Next, we move the orgin point of the line to the central of the symbol.
```javascript
myLine.SetOrgin(0, 50);
```
Now, we would move the symbol to central of the layer screen.
```javascript
myLine.SetPosition(320/2, 480/2);
```
### Rendering the layout
Finally, we would like to render the layer by using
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

// Create new line symbol
let myLine = new Carem.SymbolLine(layer);
myLine.SetStartPoint(0, 0);
myLine.SetEndPoint(0, 100);
myLine.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
myLine.SetOrgin(0, 50);
myLine.SetPosition(320/2, 480/2);

// Render the layer
layer.Swap();
```
Now, let's build your script and view it on your browser. In your terminal, let's type following command.
```
npm run build
```
Go to the browser, and we will see like as following figure.

![image](https://user-images.githubusercontent.com/9875274/155878662-17f459cc-61da-466b-80e1-86e262810143.png)

Done! We created a line symbol successfully. Good luck and see you at other guide.