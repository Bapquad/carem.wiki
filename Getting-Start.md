> *This content show you how to download and install CaremJS to your project, and I will help you make the first project by drawing the `"Hello world"` text on a canvas as well.*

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
