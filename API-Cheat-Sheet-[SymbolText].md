> *Manipulates the text symbol.*

This class extended from:

[Graphics](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BGraphics%5D), 
[SceneObject](https://github.com/Bapquad/carem/wiki/API-Cheat-Sheet-%5BSceneObject%5D)

**Parameter**
* `layer:object` - The layer contains the drawing context.

**Return**

Returns the new `SymbolText` instance.
***
### Properties
#### `DOMCanvasElement`
Holds the DOM element of canvas.

The below example show you how to access the DOM element.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolText();
layer.Add(symbol);

// Print the DOM element
console.log(symbol.DOMCanvasElement);
```
***
#### `context`
Holds the drawing context of canvas.

The below example show you how to access the drawing context.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let layer = new Carem.Layer("canvas_id");
let symbol = new Carem.SymbolText();
layer.Add(symbol);

// Print drawing context
console.log(symbol.context);
```
***
#### `fontName`
Holds the font name.

The below example show you how to access the font name.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Print the font name
console.log(symbol.fontName);
```
***
#### `fontSize`
Holds the size of the font.

The below example show you how to access the font size.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Print the font size
console.log(symbol.fontSize);
```
***
#### `textBaseline`
Holds the base line of the text.

**The list of constants**
* `CAREM_TEXT_BASELINE_TOP - 'top'`
* `CAREM_TEXT_BASELINE_BOTTOM - 'bottom'`
* `CAREM_TEXT_BASELINE_MIDDLE - 'middle'`
* `CAREM_TEXT_BASELINE_ALPHABETIC - 'alphabetic'`
* `CAREM_TEXT_BASELINE_HANGING - 'hanging'`

And the default value is `CAREM_TEXT_BASELINE_ALPHABETIC`.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Print the text base line
console.log(symbol.textBaseLine);
```
***
#### `textAlign`
Holds the alignment of the text.

**The list of constants**
* `CAREM_TEXT_ALIGN_START - 'start'`
* `CAREM_TEXT_ALIGN_END - 'end'`
* `CAREM_TEXT_ALIGN_LEFT - 'left'`
* `CAREM_TEXT_ALIGN_CENTER - 'center'`
* `CAREM_TEXT_ALIGN_RIGHT - 'right'`

And the default value is `CAREM_TEXT_ALIGN_START`.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Print the text alignment
console.log(symbol.textAlign);
```
***
#### `textList`
Holds the list of texts in the documents.

The below example show you how to access the list of texts.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Print the list of text
console.log(symbol.textList);
```
***
### Methods
#### `PushTextItem`
Pushs a text item into the documents.

**Parameter**
* `item:object` - The text item want to push. Required

**Return**

Returns the `SymbolText` instance.

**The text item**

The type of text item is object with following members

* `text:string` - The string of text.
* `x:number` - The x-coordinate position of text.
* `y:number` - The y-coordinate position of text.
* `width:number` - The width of text.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Push a text item
symbol.PushTextItem({
  'text': "Hello world", 
  'x': 120, 
  'y': 100, 
  'width': 150
});
```
***
#### `SetTextFont`
Sets the font name for text in the documents.

**Parameter**
* `fontName:string` - The name of font want to set. Required

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets the font name
symbol.SetTextFont('Arial');
```
***
#### `SetTextSize`
Sets the size of text in documents.

**Parameter**
* `size:number` - The size of font. Required

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets font size
symbol.SetTextSize(12);
```
***
#### `SetTextAlign`
Sets the alignment of text in documents.

**Parameter**
* `alignment:constant` - The alignment type want to set. Required

The constants is at `textAlign` property.

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets the alignment
symbol.SetTextAlign(CAREM_TEXT_ALIGN_START);
```
***
#### `SetTextBaseline`
Sets the baseline for text in documents.

**Parameter**
* `baseline:constant` - The type of baseline wanted to set. Required

The constants is at `textBaseLine` property.

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets the baseline
symbol.SetTextBaseline(CAREM_TEXT_BASELINE_MIDDLE);
```
***
#### `SetFont`
Sets the font of texts in document.

**Parameter**
* `fontName:string` - The name of font wanted to set. Required

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets the fontname
symbol.SetFont('Arial');
```
***
#### `SetSize`
Sets size of the text.

**Parameter**
* `fontSize:number` - The size of font wanted to set. Required

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets the size of font
symbol.SetSize(12);
```
***
#### `SetAlign`
Sets alignment for texts in documents.

**Parameter**
* `alignment:constant` - The alignment of text. Required

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets alignment of text
symbol.SetAlign(CAREM_TEXT_ALIGN_START);
```
***
#### `SetBaseLine`
Sets the baseline for texts in the document.

**Parameter**
* `baseline:constant` - The baseline wanted to set. Required

The constants is at `textBaseLine` property.

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets the baseline for the text
symbol.SetBaseline(CAREM_TEXT_BASELINE_MIDDLE);
```
***
#### `AddText`
Add text to document.

**Parameters**
* `text:string` - The text wanted to add. Required
* `x:number` - The x-coordinate position of text. Optional
* `Y:number` - The y-coordinate position of text. Optional
* `width:number` - The width of text. Optional

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Adds text to document
symbol.AddText("Hello world", 20, 10, 123);
```
***
#### `SetText`
Reset/Set the new text to document.

**Parameters**
* `text:string` - The text wanted to add. Required
* `x:number` - The x-coordinate position of text. Optional
* `Y:number` - The y-coordinate position of text. Optional
* `width:number` - The width of text. Optional

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Adds text to document
symbol.SetText("Hello world", 20, 10, 120);
```
***
#### `SetBackgroundImage`
Sets the background with an image.

**Parameters**
* `asset:object` - The asset make background. Required
* `mode:constant` - The repeat mode. Required

**The `mode` constants**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal.
* `CAREM_REPEAT_Y` - Loop for vertical.
* `CAREM_NO_REPEAT` - No-loop is used.

**Return**

Returns the `SymbolText` instance.

**Example**
```javascript
import {Carem} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Sets background image
symbol.SetBackgroundImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `SetStrokeImage`
Sets stroke color with image pattern.

**Parameters**
* `asset:object` - The asset wanted to set stroke image. Required
* `mode:constant` - The repeat mode. Required

**Return**

Returns the `SymbolText` instance.

**The `mode` constants**
* `CAREM_REPEAT` - Loop for both of horizontal and vertical.
* `CAREM_REPEAT_X` - Loop for horizontal only.
* `CAREM_REPEAT_Y` - Loop for vertical only.
* `CAREM_NO_REPEAT` - No-loop is used.

**Example**
```javascript
import {Carem, CAREM_REPEAT} from '@bapquad/carem';

let symbol = new Carem.SymbolText();

// Set stroke image
symbol.SetStrokeImage(aMgr.GetAsset("image.jpg"), CAREM_REPEAT);
```
***
#### `Draw`
Draw the symbol to drawing context.

**Parameters**
* `ratio:number` - The zoom ratio.
* `layerX:number` - The x-coordinate position of layer.
* `layerY:number` - The y-coordinate position of layer.

**Return**

Returns the void value.