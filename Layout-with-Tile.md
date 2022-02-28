> *This content show you how to layout your tiles for scenes in your game.*

### Create the tile object
The tile created by `Carem.Tile` class.
```javascript
let tree = new Carem.Tile(scene);
```
We use the tile for layout the trees of the scene.
### Layout the tiles
We can add cell with an asset for layout the tile of the scene.
```javascript
tree.AddCell(asset, 0, 0);
tree.AddCell(asset, 320, 0);
tree.AddCell(asset, 640, 0);
```
![image](https://user-images.githubusercontent.com/9875274/155985171-c7866899-f318-4fc5-a8fe-1282d2be1c22.png)

Done! Good Luck and see you at other guide.