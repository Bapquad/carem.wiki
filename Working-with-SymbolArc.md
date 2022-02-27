> *In this guide, we will work with the `SymbolArc`.*

Making an arc symbol with CaremJS easily by using the `Carem.SymbolArc` class.

### Create new a SymbolArc
Let's prepare the script with a layer like as following.
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100);
```
Next, we will create new an empty symbol arc by adding the below code into your script
```javascript
let myArc = new Carem.SymbolArc(layer);
```
Then, we give our symbol a strock color like as following
```javascript
myArc.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
```
Next, we set the size of the symbol arc.
```javascript
myArc.SetSize(100, 100);
```
We give our arc symbol the size that `width=100px`, and `height=100px`.

Next, we can set the slice angle by using
```javascript
myArc.SetSlice(0, 90);
```
The begin angle is `0`, mean that it will slice from the right side of the arc (`cos(0) = 1`). And end angle is `90` (`sin(90) = 1`).

Next, we move the orgin of the arc to right about `50px`, and to bottom about `50px` by adding the following code.
```javascript
myArc.SetOrgin(50, 50);
```
Finally, we will set our symbol a position, so that it's in the central of screen like as following.
```javascript
myArc.SetPosition(320/2, 480/2);
```
The full code for create an arc symbol look like as following
```javascript
// Create new symbol arc
let myArc = new Carem.SymbolArc(layer);
myArc.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
myArc.SetSize(100, 100);
myArc.SetSlice(0, 90);
myArc.SetOrgin(50, 50);
myArc.SetPosition(320/2, 480/2);
```
### Rendering the layout
Now, we can render the our screen by adding
```javascript
// Swap your drawing
layer.Swap();
```
Then, your full source look like as following
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100);

// Create new symbol arc
let myArc = new Carem.SymbolArc(layer);
myArc.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
myArc.SetSize(100, 100);
myArc.SetSlice(0, 90);
myArc.SetOrgin(50, 50);
myArc.SetPosition(320/2, 480/2);

// Swap your drawing
layer.Swap();
```
For viewing the result on your browser, we need to build the our script. Let's type the following command in your terminal.
```
npm run build
```
Now, we load the result on your browser and we got like as following figure.

![image](https://user-images.githubusercontent.com/9875274/155877077-e21d0921-4bdf-4798-b249-e9c6c3c15be7.png)

Done! we create an arc symbol successfully. Good luck and see you at the other guide.