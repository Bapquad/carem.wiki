> *This content show you how to work with scroller component of CaremJS.*

### Create the scroller
The scroller created by `Carem.Scroller` class.
```javascript
let earth = new Carem.Scroller(asset, scene);
```
The default direct move from right to left. we can change the direction with `SetDirect` method.

Or use the flip the scroller like as following
```javascript
earth.SetFlip(CAREM_FLIP_HORIZONTAL);
```
### Setup the velocity
The scroller velocity can changed by using
```javascript
earth.SetVelocity(0.25);
```
![image](https://user-images.githubusercontent.com/9875274/155984383-e86bfa60-c3bc-4d31-b1bd-e0b041b1c768.png)

Good luck and see you at other guide.