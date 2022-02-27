> *In this guide, we understand how to draw an oval shape.*

We creates an oval symbol with the `Carem.SymbolOval` class.

### Create new a SymbolOval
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
let myOval = new Carem.SymbolOval(layer);
```
Next, we set the size of oval like as following
```javascript
myOval.SetSize(80, 100);
```
Next, we give the oval a stroke color.
```javascript
myOval.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
```
Then, we move the orgin point to central of the symbol.
```javascript
myOval.SetOrgin(40, 50);
```
And move the symbol to central of the layer screen.
```javascript
myOval.SetPosition(320/2, 480/2);
```
### Rendering the layout
Next, we render the layer by using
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

// Create new oval symbol
let myOval = new Carem.SymbolOval(layer);
myOval.SetSize(80, 100);
myOval.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
myOval.SetOrgin(40, 50);
myOval.SetPosition(320/2, 480/2);

// Render the layer
layer.Swap();
```
Finally, we will build the script and view it on your browser.
```javascript
npm run build
```
When view it on the browser that like as following figure.

![image](https://user-images.githubusercontent.com/9875274/155879075-fef7160d-96a0-47f4-80f3-82b5971a7d7c.png)

Done! we created the oval symbol, Good luck and see you at the next guide.