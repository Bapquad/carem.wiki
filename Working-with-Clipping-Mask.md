> *This content guide you create a complex symbol with clipping mask.*

To be continue this guide, We reuse the source of the [Working with SymbolImage](https://github.com/Bapquad/carem/wiki/Working-with-SymbolImage).
### Setup the clipping mask
Now, we modify the `view` function like as following
```javascript
function view() 
{
  // Create new layer
  let layer = new Carem.Layer("drawing");

  // Set the layer background
  layer.SetBackground(200, 225, 255, 100); 
	
  let myRect = new Carem.SymbolRoundRect(layer);
  myRect.SetRadius(15);
  myRect.SetSize(80, 80);
  myRect.SetStrokeColor([{r:0, g:0, b:0, a:100, stop:0}]);
  myRect.SetOrgin(40, 40);
  myRect.SetPosition(320/2, 480/2);
  myRect.SetMask();

  // Create new image symbol
  let myImage = new Carem.SymbolImage(aMgr.GetAsset("tree.jpg"), layer);
  myImage.SetOrgin(50, 50);
  myImage.SetPosition(320/2, 480/2);
  myImage.EndMask();
	
  // Render the layer
  layer.Swap();
}
```
We create a rounded rectangle for mask and then clipping the image by setting the mask for the rounded rectangle.
```javascript
myRect.SetMask();
```
Then, at the image symbol we stop the clipping.
```javascript
myImage.EndMask();
```
### Rebuild the application
Now we rebuild the application and receives the result like as following

![image](https://user-images.githubusercontent.com/9875274/155881684-2667ca99-c733-43c9-92e0-b3ffa2e1bd43.png)

We had done clipping. Good luck and see you at other guide.