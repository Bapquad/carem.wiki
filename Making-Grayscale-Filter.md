> *In this guide, we make the grayscale filter with an image.*

To be continue this guide, we reuse the code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.

### Setup the Grayscale filter
For making the `Grayscale` filter, let's modify the `myImage` with the following code to your source.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(Carem.Filter.GrayScale);
```
We use the `Carem.Filter.GrayScale` constant for filtering the image with Grayscale.
### Build the application
Now, let's rebuild the application and run it on the browser, it look like as following.

![image](https://user-images.githubusercontent.com/9875274/155948726-e9dee80b-344c-4dfb-b282-50b290b4dba2.png)

Done! we had finished the making a grayscale filler for the image. Good luck and see you at other guide.