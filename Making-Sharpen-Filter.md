> *In this guide, we make the Sharpen filter with an image.*

To be continue with this guide, we reuse the source code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.
### Setup the Sharpen filter
Open the source code and modify the source like as following.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(Carem.Filter.Convolute, [0, -1, 0, -1, 5, -1, 0, -1, 0]);
```
We would use the Convolute filter for making the Sharpen with array of params.
```javascript
[0, -1, 0, -1, 5, -1, 0, -1, 0]
```
You can change this array for testing with different results.
### Build the application
Let's rebuild the application and we retrieves the result like as following.

![image](https://user-images.githubusercontent.com/9875274/155952692-37a9e8b0-3d7e-40e2-9dea-2c78437364c7.png)

Done! we had finished to make the Sharpen filter for the image symbol. Good luck and see you at other guide.