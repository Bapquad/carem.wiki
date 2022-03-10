> *Contains the functions about mathematics.*

### Methods
#### `Min`
[static] Used to compare and retrieves the min value.

**Parameters**
* `value1:number` - The first number. Required
* `value2:number` - The last number. Required

**Return**

Returns the number presents the min number.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let min = Carem.Math.Min(10, 5);

// Print the min number.
console.log(min);
```
***
#### `Max`
[static] Used to compare and retrieves the max value.

**Parameters**
* `value1:number` - The first number. Required
* `value2:number` - The last number. Required

**Return**

Returns the number presents the max value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let max = Carem.Math.Max(10, 5);

// Print the max value.
console.log(max);
```
***
#### `RadianFromAngle`
[static] Converts the angle to the radian.

**Parameter**
* `angle:number` - The given angle. Required

**Return**

Returns the number presents the radian.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let radian = Carem.Math.RadianFromAngle(45);

// Print the radian number.
console.log(radian);
```
***
#### `AngleFromRadian`
[static] Converts the radian to the angle.

**Parameter**
* `radian:number` - The given radian. Required

**Return**

Returns the number presents the angle.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let angle = Carem.Math.AngleFromRadian(3.14);

// Print the angle number.
console.log(angle);
```
***
#### `VectorFromAngle`
[static] Converts the angle to vector.

**Parameter**
* `angle:number` - The given angle. Required

**Return**

Returns the object present the vector.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let vector = Carem.Math.VectorFromAngle(45);

// Print the vector.
console.log(vector);
```
***
#### `VectorFromRadian`
[static] Converts the radian to the vector.

**Parameter**
* `radian:number` - The given radian. Required

**Return**

Returns the object presents the vector.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let vector = Carem.Math.VectorFromRadian(3.14);

// Print the vector
console.log(vector);
```
***
#### `Random`
[static] Retrieves the random number.

**Parameters**
* `min:number` - The limit min number. Required
* `max:number` - The limit max number. Required

**Return**

Returns the number presents the value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let random = Carem.Math.Random(1, 10);

// Print the random number.
console.log(random);
```
***
#### `IntRandom`
[static] Retrieves the random integer.

**Parameters**
* `min:integer` - The limit min number. Required
* `max:integer` - The limit max number. Required

**Return**

Returns the number presents the random integer.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let random = Carem.Math.IntRandom(1, 100);

// Print the random integer.
console.log(random);
```