> *In this guide, we will work with the `SymbolCircle`.*

Creating a circle symbol by using the `Carem.SymbolCircle` class.

### Create a new SymbolCircle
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
let myCircle = new Carem.SymbolCircle(layer);
```
Next, we give our cirlce a distance about `100px`.
```javascript
myCircle.SetDistance(100);
```
Next, we will set the circle a stroke color like as following.
```javascript
myCircle.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
```
Then, we move the circle orgin to the central of the symbol by using
```javascript
myCircle.SetOrgin(50, 50);
```
Finally, we set the circle be in the central of the layer screen.
```javascript
myCircle.SetPosition(320/2, 480/2);
```
### Rendering the layout
And now, we render the layer with following.
```javascript
layer.Swap();
```
The full source would look like as following
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(200, 225, 255, 100);

// Create new a circle symbol
let myCircle = new Carem.SymbolCircle(layer);
myCircle.SetDistance(100);
myCircle.SetStrokeColor([{r:0, g:0, b:0, a:1, stop:0}]);
myCircle.SetOrgin(50, 50);
myCircle.SetPosition(320/2, 480/2);

// Swap your drawing
layer.Swap();
```
Let's build the script and view the result on your browser.
```
npm run build
```
In the browser, we will see like as following figure.

![image](https://user-images.githubusercontent.com/9875274/155878509-f8e065f1-b68d-47d4-a359-aaf49879d964.png)

Done! We created successfully a circle with CaremJS. Good luck and see you at other guide.