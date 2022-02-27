> *This content show you how to download and install CaremJS to your project, and I will help you make the first project by drawing the `"Hello world"` text on a canvas as well.*

### Setup the programming essentials
First, you should install some tools for creating a project with NodeJS.
1. Setup [NodeJS](https://nodejs.org/en/) with lastest version.
2. Setup Parcel bundler at [here](https://parceljs.org/).

### Download full source code.
CaremJS is an open source project allow you download and modify with your preferrences.

So that, you can download full source on the Github.com at `https://github.com/bapquad/carem`.

### Download the samples
You can download the samples of the guides at [here](https://github.com/bapquad/samples).

### Installation
You maybe just want to install it into your project by using
```
npm install --save @bapquad/carem
```
Now, in your source code, you can import it
```javascript
import {Carem} from '@bapquad/carem'
```

### The first trailer
![ARC-SYMBOL](https://user-images.githubusercontent.com/9875274/155870380-7f7f5613-15ff-41e5-9342-e72f74871354.JPG)

This is the arc symbol, it's made from CaremJS. The full source code is used to create an arc symbol like as following.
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

### Create a new project
After setup **NodeJS** and **Parcel** on your machine, let's create the new folder and name it with "HelloWorld", then go to inside the *`HelloWorld`* folder and  type the following command into your terminal to create new project.
```
npm init -y
```
It will automatically generate a *`package.json`* file into your *`HelloWorld`* folder.

Now, open *`package.json`* file into your editor and edit the `scripts` section like as the below code.
```javascript
{
  ...
  "scripts": {
    "start": "parcel public/index.html",
    "build": "parcel build src/app.js"
  }
  ...
}
```
Next, still be in *`package.json`* file, you edit the main section like as following.
```javascript
{
  ...
  "main": "public/main.js"
  ...
}
```
Next, let's create a *`public`* folder, and then create an *`index.html`* to inside *`public`* folder with following HTML.
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="main.js" type="module"></script>
    <title>My Application</title>
  </head>
  <body>
    <canvas id="wrapper"></canvas>
  </body>
</html>
```
**Note:** The *`dist`* folder will be automatically created by **Parcel** bundler. The *`main.js`* file will be automatically created as well, you don't need to worry this file.

Next, you can create the *`src`* folder, this folder contains your code and components. Then, you can create a new script file has name *`app.js`* in the *`src`* folder and fill it with the below example.
```javascript
/** ./src/app.js */
console.log("Get Ready");
```
Now, your folders look like as following figure
```
./public
  |- index.html
./src
  |- app.js
```
So that, you created successfully a new project with **NodeJS** and **Parcel** bundler.
### Serve the project
After creating project, you can serve your project, let's run by typing the following command into your terminal
```
npm run start
```
Your project will be host at address: *http://localhost:1234*, Let's access this address in your browser.
### Build your code
Now you can modify your code in *`src/app.js`* file, then build it with the below command.
```
npm run build
```
After build your code, you maybe refresh the project on your browser in order to get the updates.

Next, you can goto the drawing the "Hello world" text to the canvas.
### Create `"HelloWorld"` text
After you had installed and created the new project, let's create the `"Hello World"` text for your apps or games.
#### Create the canvas tag
You must be create the canvas tag in order to host your graphics which you want to draw for your application.

Now, with the new created project, let's put following HTMLs to your *`index.html`* file.
```html
...
<canvas id="drawing" width="320" height="480">
  Your browser hasn't supported the canvas. Get to update your browser.
</canvas>
...
```
Then, your *`index.html`* file look like as following code.
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="main.js" type="module"></script>
    <title>My Application</title>
  </head>
  <body>
    <canvas id="drawing" width="320" height="480">
      Your browser hasn't supported the canvas. Get to update your browser.
    </canvas>
  </body>
</html>
```
#### Hacking you script
Next, you can open the *`src/app.js`* script file into your editor, and put the following code.
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(0, 0, 255, 100);

// Swap your drawing
layer.Swap();
```
On above code in your script file, First thing we have to do that import the `Carem` module into your project.
```javascript
import {Carem} from '@bapquad/carem'
```
Next, we created a layer contains drawing objects.
```javascript
// Create new layer
let layer = new Carem.Layer("drawing");
```
Then, we will set a background color to our layer like as below code
```javascript
// Set the layer background
layer.SetBackground(0, 0, 255, 100);
```
For rendering the drawing, we have to swap the layer with `Swap` method like as following code.
```javascript
// Swap your drawing
layer.Swap();
```
Now, let's build your code by typing the following command in your terminal.
```
npm run build
```
When we run your project in the browser, we have the result like as the following figure.

![Figure-1](https://user-images.githubusercontent.com/9875274/155874946-826753bd-983a-4d2a-aead-60c820f1fb1b.JPG)

#### Puts the `"Hello world"` text
Now, we can write some texts into your canvas by using `Carem.SymbolText` class. Let's add to your script with the following code.
```javascript
let text = new Carem.SymbolText();
text.AddText("Hello World", 320/2, 480/2);
text.SetBackground([{r:255, g:255, b:255, a:1, stop:0}]);
text.SetSize(48);
text.SetAlign("center");
text.SetFont("Times New Roman");
layer.Add(text);
```
Then, your script file look like as following
```javascript
import {Carem} from '@bapquad/carem'

// Create new layer
let layer = new Carem.Layer("drawing");

// Set the layer background
layer.SetBackground(0, 0, 255, 100);

// Create the "Hello world" text
let text = new Carem.SymbolText();
text.AddText("Hello World", 320/2, 480/2);
text.SetBackground([{r:255, g:255, b:255, a:1, stop:0}]);
text.SetSize(48);
text.SetAlign("center");
text.SetFont("Times New Roman");
layer.Add(text);

// Swap your drawing
layer.Swap();
```
OK, now we maybe rebuild your script one more again, and receives the result on your browser like as following figure

![Figure-2](https://user-images.githubusercontent.com/9875274/155875071-cab4d354-da19-4908-bc04-47046344906e.JPG)

Great! now allow me explain about the above code we created.

First, we use the `Carem.SymbolText` class to create new a text object.
```javascript
let text = new Carem.SymbolText();
```
Next, we add some text such that `"Hello world"` into the text object with the position be in the central of the layer.
```javascript
text.AddText("Hello World", 320/2, 480/2);
```
Next, we set the text color with `SetBackground` method like as following code. 
```javascript
text.SetBackground([{r:255, g:255, b:255, a:1, stop:0}]);
```
Since the color maybe gradient colors, I will use the array of colors that `[{r:255, g:255, b:255, a:1, stop:0}]`.

Next, we set the font size for the text with `48` value.
```javascript
text.SetSize(48);
```
Then, we set text alignment with center of the text line.
```javascript
text.SetAlign("center");
```
Next, we set some font name into our text.
```javascript
text.SetFont("Times New Roman");
```
Finally, we will add the text into our layer.
```javascript
layer.Add(text);
```
Easy done! we had a screen with the `"Hello world"` text. Good luck and see you at the another content.