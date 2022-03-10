> *Contains the graphics filter.*

### Methods
#### `GrayScale`
[static] Used to filter the image symbol with white/black ratio.

**Parameter**
* Has no parameter.

**Return**

Returns the owner object used `GrayScale` filter.

The following example show you how to use `GrayScale` filter.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let image = new Carem.SymbolImage(aMgr.GetAsset("image.jpg"));
image.SetFilter(Carem.Filter.GrayScale);
```
***
#### `Brightness`
Used to increase or decrease the brightness of image symbol.

**Parameter**
* `amount:number` - The desired brightness. Required

**Return**

Returns the owner object used `Brightness` filter.

The below example show you how to use `Brightness` filter.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let image = new Carem.SymbolImage(aMgr.GetAsset("image.jpg"));
image.SetFilter(Carem.Filter.Brightness, 100);
```
***
#### `Threshold`
Used to filter with white/black color.

**Parameter**
* `amount:number` - The desired threshold amount. Required

**Return**

Returns the owner object used `Threshold` filter.

The below example show you how to use the `Threshold` filter.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let image = new Carem.SymbolImage(aMgr.GetAsset("image.jpg"));
image.SetFilter(Carem.Filter.Threshold, 100);
```
***
#### `Convolute`
Used to filter with convolute. Makes noise or sharpen for the image symbol.

**Parameters**
* `weight:number` - The weight of convolute filter. Required
* `opaque:number` - The desired opaque amount. Optional

**Return**

Returns the owner object used `Convolute` filter.

The below example show you how to use `Convulute` filter.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let image = new Carem.SymbolImage(aMgr.GetAsset("image.jpg"));
image.SetFilter(Carem.Filter.Convolute, [0,-1,0,-1,0,-1,0,-1,0]);
```
***
#### `ConvoluteFloat32`
Used to filter with convolute and float32, Make the noise and sharpen the image symbol.

**Parameters**
* `weight:array` - The weight of convolute. Required
* `opaque:number` - The desired opaque amount. Optional

**Return**

Returns the owner object used `ConvoluteFloat32` filter.

The below example show you how to use `ConvoluteFloat32` filter.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let image = new Carem.SymbolImage(aMgr.GetAsset("image.jpg"));
image.SetFilter(Carem.Filter.ConvoluteFloat32, [0,-1,0,-1,0,-1,0,-1,0]);
```