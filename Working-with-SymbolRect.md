> *This guide show you how to draw a rectangle into the canvas.*

The rectangle symbol drawed by using the `Carem.SymbolRect` class.
### Create new a rectangle symbol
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
let myRect = new Carem.SymbolRect(layer);
```
Next, we set the size of the rectangle with the width and the height like as following
```javascript
myRect.SetSize(100, 50);
```
Next, we will give the rectangle a stroke color
```javascript
myRect.SetStrokeColor([{r:0, g:0, b:0, a:100, stop: 0}]);
```
Then, we move the orgin point to the central of the symbol
```javascript
myRect.SetOrgin(50, 25);
```
And now we move the symbol to the central of the screen
```javascript
myRect.SetPosition(320/2, 480/2);
```
### Rendering the layout
Let's add the following code into your script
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

// Create new rectangle symbol
let myRect = new Carem.SymbolRect(layer);
myRect.SetSize(100, 50);
myRect.SetStrokeColor([{r:0, g:0, b:0, a:100, stop: 0}]);
myRect.SetOrgin(50, 25);
myRect.SetPosition(320/2, 480/2);

// Render the layer
layer.Swap();
```
and build the script by typing the following command on your terminal.
```javascript
npm run build
```
Now on your browser you can receive the result look like as following figure

![image](https://user-images.githubusercontent.com/9875274/155880916-7aa06185-63a3-45f6-8c1e-e0ec1dd13c7d.png)

Done! We created a rectangle on the screen. Good luck and see you at the other guide.