> *In this guide, we make the Blur filter with an image.*

To be continue with this guide, we reuse the source code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.
### Setup the Blur filter
Open the source code in your editor and modify the source code like as following.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(Carem.Filter.Convolute, [1/9, 1/9, 1/9, 1/9, 1/9, 1/9, 1/9, 1/9, 1/9]);
```
We would use the Convolute filter for making the blur image with array of params.
```javascript
[1/9, 1/9, 1/9, 1/9, 1/9, 1/9, 1/9, 1/9, 1/9]
```
You can change these params for testing.
### Build the application
Now we rebuild this application and run test in your browser.

![image](https://user-images.githubusercontent.com/9875274/155953520-3dcfe6fa-ac8e-470f-bab0-2db89f8306d4.png)

Done! we had finished to make the Blur filter for the image symbol. Good luck and see you at other guide.

