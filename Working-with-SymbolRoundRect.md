> *In this guide, we create a rounded rectangle into the canvas.*

The rounded rectangle drawn by using the `Carem.SymbolRoundRect` class.
### Create new a rounded rectangle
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
let myRound = new Carem.SymbolRoundRect(layer);
```
Next, we set the rounded corners like as following
```javascript
myRound.SetRadius(10);
```
Next, we give the rounded rectangle a size.
```javascript
myRound.SetSize(100, 50);
```
Next, we set the rounded rectangle a stroke color.
```javascript
myRound.SetStrokeColor([{r:0, g:0, b:0, a:100, stop: 0}]);
```
Then, we move the orgin point to central of the symbol
```javascript
myRound.SetOrgin(50, 25);
```
And now we move the rounded rectangle to central of the srceen
```javascript
myRound.SetPosition(320/2, 480/2);
```
### Rendering the layout
Finally we would render the layer like as following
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

// Create new rounded rectangle symbol
let myRound = new Carem.SymbolRoundRect(layer);
myRound.SetRadius(10);
myRound.SetSize(100, 50);
myRound.SetStrokeColor([{r:0, g:0, b:0, a:100, stop: 0}]);
myRound.SetOrgin(50, 25);
myRound.SetPosition(320/2, 480/2);

// Render the layer
layer.Swap();
```
Now, let's build the source and retrieve the result on your browser
```
npm run build
```
On your browser you will see like following figure

![image](https://user-images.githubusercontent.com/9875274/155881048-4c447e3f-3694-48ee-b40e-d96f5d57f8ac.png)

Done! we created the rounded rectangle. Good luck and see you at other guide.