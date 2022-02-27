> *This guide show you how to draw an image into the canvas with CaremJS.*

Since the image symbol use the image in drawing. we should add the `AssetManager` which download the image asset into program. First, we should import some utilities like as following.
```javascript
import {Carem, Tick, UnTick} from '@bapquad/carem'

// Create new a asset manager
let aMgr;
```
### Create your image symbol
We would create a function in order to view your image. Let's add following code into your script.
```javascript
function view() 
{
  // Create new layer
  let layer = new Carem.Layer("drawing");

  // Set the layer background
  layer.SetBackground(200, 225, 255, 100); 

  // Create new image symbol
  let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
  myImage.SetOrgin(50, 50);
  myImage.SetPosition(320/2, 480/2);
	
  // Render the layer
  layer.Swap();
}
```
Your image symbol created by using the `Carem.SymbolImage` class.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
```
We set some property such that orgin point and position, both of all to central of the screen.
### Load in progress
Next, we create a function for tracing the asset download progress like as following.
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
    tickID = Tick(loading);
  }
}
```
When the progress completely, we stop the loading and turn on the view function.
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
  aMgr = new Carem.AssetManager("jpg|gif|png");
  aMgr.QueueFile("tree.jpg");
  aMgr.QueueDownloadAll();
  return loading();
} 

let tickID = init();
```
You can understand about `AssetManager` by read referrence documentation.

So the full source would look like as following
```javascript
import {Carem, Tick, UnTick} from '@bapquad/carem'

// Create new a asset manager
let aMgr;

function view() 
{
  // Create new layer
  let layer = new Carem.Layer("drawing");

  // Set the layer background
  layer.SetBackground(200, 225, 255, 100); 

  // Create new image symbol
  let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
  myImage.SetOrgin(50, 50);
  myImage.SetPosition(320/2, 480/2);
	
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
    tickID = Tick(loading);
  }
}

function init() 
{
  aMgr = new Carem.AssetManager("jpg|gif|png");
  aMgr.QueueFile("tree.jpg");
  aMgr.QueueDownloadAll();
  return loading();
} 

let tickID = init();
```
### Build your program
Finally, you can build the source and get the result on your browser. Let's type the following command in your terminal.
```javascript
npm run build
```
After built your application, you would like to view it on the browser, it look like as following figure.

![image](https://user-images.githubusercontent.com/9875274/155881519-421aa535-f904-46c9-a98c-33ece6b5e7a7.png)

Done! we created successfully a image symbol. Good luck and see you at other guide.