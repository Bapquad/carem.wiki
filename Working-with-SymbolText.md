> *This guide show you how to draw a text into the canvas.*

Since the text symbol would use the font-face, we would need to load the font ino program. The `AssetManager` help you this problem. First, we should import some utilities like as following.
```javascript
import {Carem, Tick, UnTick} from '@bapquad/carem'

// Create new a asset manager
let aMgr;
```
### Create your text image
We would create a function in order to view your text. Let's add following code into your script.
```javascript
function view() 
{
  // Create new layer
  let layer = new Carem.Layer("drawing");

  // Set the layer background
  layer.SetBackground(200, 225, 255, 100); 
	
  // Create new text symbol
  let myText = new Carem.SymbolText(layer);
  myText.SetBackground([{r:0, g:0, b:0, a:1, stop:0}]);
  myText.SetSize(48);
  myText.SetAlign("center");
  myText.SetFont("vastshadow.woff2");
  myText.AddText("Hello", 320/2, 480/2);
	
  // Render the layer
  layer.Swap();
}
```
We use the `Carem.SymbolText` to create the new empty text symbol.
```javascript
let myText = new Carem.SymbolText(layer);
```
Now, we give the text a font-name like as following
```javascript
myText.SetFont("vastshadow.woff2");
```
Then, we give the text a size about `48px`.
```javascript
myText.SetSize(48);
```
Next, we set the text color by using
```javascript
myText.SetBackground([{r:0, g:0, b:0, a:1, stop:0}]);
```
Next, we set alignment to central of the text line
```javascript
myText.SetAlign("center");
```
Next, we add a text string like as following
```javascript
myText.AddText("Hello", 320/2, 480/2);
```
And now, we render the screen layout by using
```javascript
// Render the layer
layer.Swap();
```
### Load in progress
We need to load the font asset into the program, let's create a function like as following
```javascript
function loading() 
{
  if(aMgr.IsComplete()) 
  {
    UnTick(tickID);
    view();
  }
  else 
  {
    return Tick(loading);
  }
}
```
After loaded completely, it's stop the loading, and view the layout.
```javascript
if(aMgr.IsComplete()) 
{
  UnTick(tickID);
  view();
}
```
### Start the program
Now, we should initialize the program by add following code.
```javascript
function init() 
{
  aMgr = new Carem.AssetManager("jpg", "mp3", "woff2");
  aMgr.QueueFile("vastshadow.woff2");
  aMgr.QueueDownloadAll();
  return loading();
} 
```
Call the `init` function and run the program
```javascript
let tickID = init();
```
So now, the full source look like as following
```javascript
import {Carem, Tick, UnTick} from '@bapquad/carem'

let aMgr;

function view() 
{
  // Create new layer
  let layer = new Carem.Layer("drawing");

  // Set the layer background
  layer.SetBackground(200, 225, 255, 100); 
	
  // Create new text symbol
  let myText = new Carem.SymbolText(layer);
  myText.SetFont("vastshadow.woff2");
  myText.SetSize(48);
  myText.SetBackground([{r:0, g:0, b:0, a:1, stop:0}]);
  myText.SetAlign("center");
  myText.AddText("Hello", 320/2, 480/2);
	
  // Render the layer
  layer.Swap();
}

function loading() 
{
  if(aMgr.IsComplete()) 
  {
    UnTick(tickID);
    view();
  }
  else 
  {
    return Tick(loading);
  }
}

function init() 
{
  aMgr = new Carem.AssetManager("jpg", "mp3", "woff2");
  aMgr.QueueFile("vastshadow.woff2");
  aMgr.QueueDownloadAll();
  return loading();
} 

let tickID = init();
```
### Build your program
Finally, you can build the source and get the result on your browser. Let's type the following command in your terminal.
```
npm run build
```
On the browser, it look like as following figure

![image](https://user-images.githubusercontent.com/9875274/155881399-88ccd7d1-e228-41b3-8d80-a14daa4e02cf.png)

Done! We had drawn the text into the canvas layout. Good luck and see you at other guide.