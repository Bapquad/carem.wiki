> *In this guide, understanding about how to work with world limit feature in CaremJS.*

### Setup world limit for a sprite
We use the `SetWorldLimit` and `SetWorldLimitTest` method for making the world limit. By example.
```javascript
import {Carem, CAREM_LIMIT_BOTTOM} from '@bapquad/carem'

export default class Fish 
{
  constructor(asset, scene) 
  {
    let fish = new Carem.StaticSprite(asset, 0, 0, 201, 120, scene);
    fish.SetOrgin(100, 50);
    fish.SetScale(0.5, 0.5);
    fish.SetPosition(320/2, 0);
    fish.HorizontalFlip();
    fish.SetGravity(2.0);
    fish.EnableGravity();
    fish.SetWorldLimit(0, 0, 320, 480);
    fish.SetWorldLimitTest((limit) => this.worldLimit(limit, fish));
  }
	
  worldLimit(limit, fish) 
  {
    if(CAREM_LIMIT_BOTTOM==limit) 
    {
      fish.DisableGravity();
      fish.AddPositionY(-1);
    }
  }
}
```
### The world limit constants
With the world limit test function, we make gravity disabled at the bottom of the screen.
```javascript
if(CAREM_LIMIT_BOTTOM==limit) 
{
  fish.DisableGravity();
  fish.AddPositionY(-1);
}
```
Finally, Let's build the application and view the result on your browser.

Done! we had finished for making world limit easily.