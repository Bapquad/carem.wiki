> *In this guide, we make the Brightness filter with an image.*

To be continue with this guide, we reuse the source code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.
### Setup the Brightness filter
For making the Brightness filter, let's modify the `myImage` with the following code to your source.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(Carem.Filter.Brightness, 100);
```
We would use `Carem.Filter.Brightness` constant to increase or decrease the brightness of the image. In this case we filter with `100` value. You can try to change it for testing.
### Build the application
Now, we rebuild the source and run the application on your browser.

![image](https://user-images.githubusercontent.com/9875274/155950107-90a1359d-a7f3-41f7-a917-a172a317b2fc.png)

Done! we had finished to make the Brightness filter for the image symbol. Good luck and see you at other guide.