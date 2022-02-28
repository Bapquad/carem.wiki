> *This guide show you how to programming game with the physics in CaremJS.*

In this guide, we would learn how to make the gravity force with a static sprite.
### Create the Fish class
First, we create new the class with Fish named like as following.
```javascript
// file: fish.js
import {Carem} from '@bapquad/carem'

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
  }
}
```
The class would create new a `StaticSprite` instance, then set some properties for our fish.
### Set Gravity Force
For gravity we use `2.0` value for the fish under water environment.
```javascript
fish.SetGravity(2.0);
```
Then, we enable the gravity force on the fish like as following.
```javascript
fish.EnableGravity();
```
Now, in the source code of application which we created new the `Fish` object in `start` function like as following.
```javascript
// file: app.js
function start() 
{
  ...
  let fish = new Fish(aMgr.GetAsset("fish.png"), scene);
  return Tick(gaming);
}
```
### Build the application
Maybe you would like to build the application and open your application on the browser, and test the result.

![image](https://user-images.githubusercontent.com/9875274/155981312-8da17c59-21ca-4804-8b6c-cb5b9bb041c0.png)

You can see the our fish dropping from the top to bottom of the screen.