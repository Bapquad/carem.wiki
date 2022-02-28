> *In this guide, we customize a filter with an image.*

To be continue with this guide, we reuse the source code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.
### Setup the Customize filter
Now, let's go to and modify the source code like as following.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(Carem.Filter.Convolute, [-1,-1,-1, 0, 0, 0, 1, 1, 1], true);
```
We would use the Convolute filter for making the customize filter with array of params.
```javascript
[-1,-1,-1, 0, 0, 0, 1, 1, 1]
```
You can change these params for testing.
### Build the application
Let's build the application and test in your browser.

![image](https://user-images.githubusercontent.com/9875274/155955906-5cfcc694-da74-4829-a5d6-6b00e7197354.png)

Done! we had finished to make the customize filter for the image symbol. Good luck and see you at other guide.