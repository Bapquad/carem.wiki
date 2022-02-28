> *This content show you how to work with button in CaremJS.*

### Setup the image position
You can set position of the image of button like as a sprite.
```javascript
let btn = new Carem.Button(asset, 0, 0, 180, 30, scene);
btn.SetImagePositionY(-0);
```
### Setup the button event
The button has three event such that `mouseUp`, `mouseMove`, `mouseDown`.
```javascript
btn.onMouseUp(()=>this.mouseRelease());
```
With the `mouseup` event, when the mouse button released, the event callback called.
```javascript
btn.onMouseDown(()=>this.mouseDown());
```
With the `mousedown` event, when the mouse button pressed, the event callback called.
```javascript
btn.onMouseMove(()=>this.mouseMove());
```
With the mousemove event, when the mouse move over the button, the event callback called.