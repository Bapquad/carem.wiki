> *In this guide, we make the Threshold filter with an image.*

To be continue with this guide, we reuse the source code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.
### Setup the Threshold filter
Now go to and modify the source like as following.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(Carem.Filter.Threshold, 100);
```
We would use the `Carem.Filter.Threshold` constant with `100` value. You can change this value for testing.
### Build the application
Let's rebuild the application and we retrieves the result like as following.

![image](https://user-images.githubusercontent.com/9875274/155951062-9881915c-616d-463c-a8a5-ae639545922d.png)

Done! we had finished to make the Threshold filter for the image symbol. Good luck and see you at other guide.