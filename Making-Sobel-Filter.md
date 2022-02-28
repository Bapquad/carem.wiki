> *In this guide, we make the Subel filter with an image.*

To be continue with this guide, we reuse the source code from [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage) guide.
### Setup the Sobel filter
Now go to and modify the source like as following.
```javascript
// Create new image symbol
let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
myImage.SetOrgin(50, 50);
myImage.SetPosition(320/2, 480/2);
myImage.SetFilter(function(px) {
  px = Carem.Filter.GrayScale(px);
  let vertical = Carem.Filter.ConvoluteFloat32(px, [-1,-2,-1, 0, 0, 0, 1, 2, 1]);
  let horizontal = Carem.Filter.ConvoluteFloat32(px, [-1,0,1, -2,0,2, -1,0,1]);
  let id = Carem.Filter.CreateImageData(vertical.width, vertical.height);
  for (var i=0; i<id.data.length; i+=4) {
    var v = Math.abs(vertical.data[i]);
    id.data[i] = v;
    var h = Math.abs(horizontal.data[i]);
    id.data[i+1] = h
    id.data[i+2] = (v+h)/4;
    id.data[i+3] = 255;
  }
  return id;
});
```
We would the the function callback for making the Sobel filter with image symbol.
### Build the application
Let's build the application and test on your browser.

![image](https://user-images.githubusercontent.com/9875274/155954770-0aad6063-c24f-4827-9dff-218249c4eed1.png)

Done! we had finished to make the Sobel filter for the image symbol. Good luck and see you at other guide.

