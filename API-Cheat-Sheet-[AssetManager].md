> *Manages the project's asset such as sounds, images and fonts.*

**Parameters**
* `imageType:string` - List of types for images. Required
* `soundType:string` - List of types for sounds. Optional
* `fontType:string` - List of typees for fonts. Optional

**Return**

Returns the `AssetManager` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg|gif|png","wav|ogg|mp3");
aMgr.QueueFile("images/flower.jpg");
aMgr.QueueFile("images/load_bar.png");
aMgr.QueueFile("images/img_lamp.jpg");
aMgr.QueueFile("images/filter-sample.jpg");
aMgr.QueueDownloadAll();

let timer = setInterval(function() {
  if(aMgr.IsComplete()) 
  {
    clearInterval(timer);
    console.log("Load Complete!");
  }
}, 1000);
```
***
### Properties
#### `queueType`
Holds the type of assets such as image and audio.

An array present data member describe the type of assets in your program such as image or audio.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("gif|png|jpg", "ogg|mp3|wav");

// Print type of assets
console.log(aMgr.queueType);
```
***
#### `errorCount`
The number of errors occurs in during load assets.

Retrieves the number of loading errors.

This example show you how to access `errorCount` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("gif|png|jpg", "ogg|mp3|wav");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the error count.
console.log(aMgr.errorCount);
```
***
#### `successCount`
Holds the number of assets loaded successfully.

Retrieves the number of assets loaded successfully.

The below example show you how to access `successCount` member.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("gif|png|jpg", "ogg|mp3|wav");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the success count
console.log(aMgr.successCount);
```
***
#### `assetList`
Holds the list of assets.

Retrieves the list of assets in your game.

The below example show you how to access to the asset list of the asset manager.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("gif|png|jpg", "mp3|ogg|wav");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the list of assets
console.log(aMgr.assetList);
```
***
### Methods
#### `GetErrorNumber`
Retrieves the number of errors occurs when load the asset.

**Parameter**
* Has no parameter.

**Return**

Returns the number of loading errors.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the error count
console.log(aMgr.GetErrorNumber());
```
***
#### `GetSuccessNumber`
Retrieves the number of assets completely loaded.

**Parameter**
* Has no parameter.

**Return**

Returns the number of assets loaded successfully.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the success count
console.log(aMgr.GetSuccessNumber());
```
***
#### `GetAssetList`
Retrieves the list of assets.

**Parameter**
* Has no parameter.

**Return**

Returns the list of assets in your game.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the list of assets
console.log(aMgr.GetAssetList());
```
***
#### `IsComplete`
Retrieves the boolean whether loading is complete or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the result of loading
console.log(aMgr.IsComplete());
```
***
#### `GetProgress`
Retrieves the progress of loading. In the percent number.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the percent of loading.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the progress of loading
console.log(aMgr.GetProgress());
```
***
#### `GetType`
Retrieves the type of the asset path.

**Parameter**
* Has no parameter.

**Return**

Returns the string is the type of path.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueDownloadAll();

// Print the type of path
console.log(aMgr.GetType("image1001.jpg"));
```
***
#### `IsQueued`
Checks the asset whether it's queued in the list or not.

**Parameter**
* `path:string` - The name of asset wanted to query. Required

**Return**

Returns the boolean value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");

// Check the asset is queued
console.log(aMgr.IsQueued("image1003.jpg"));
```
***
#### `QueueFile`
Includes the asset file into Asset Manager.

**Parameter**
* `path:string` - The path of asset file. Required

**Return**

Returns the void value.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");

// Print the list of assets
console.log(aMgr.assetList);
```
***
#### `GetAsset`
Retrieves the asset file.

**Parameter**
* `path:string` - The path of asset file. Required

**Return**

Returns the asset object.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");
aMgr.QueueDownloadAll();

// Print the target asset
console.log(aMgr.GetAsset("image1001.jpg"));
```
***
#### `QueueDownloadFile`
Download a specified file.

**Parameters**
* `index:number` - The index of the asset file. Required
* `type:number` - The type of asset file. 1 present the image type, and 2 present the audio type. Required

**Return**

Returns the `AssetManager` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");

// Download the "image1001.jpg"
aMgr.QueueDownloadFile(0, 1);
```
***
#### `QueueDownloadAll`
Download all of the queued asset files.

**Parameter**
* Has no parameter.

**Return**

Returns the `AssetManager` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let aMgr = new Carem.AssetManager("jpg");
aMgr.QueueFile("image1001.jpg");
aMgr.QueueFile("image1002.jpg");

// Download all of the asset files
aMgr.QueueDownloadAll();
```