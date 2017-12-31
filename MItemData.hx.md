## Menu Item Data

Data representation of menu items that go inside a `PageData`. This is just the data portion, the sprite object family `MItemBase` is responsible for representing the data with sprites that go inside a`VListNav`

Usually you don't have to create menu items by themselves, but rather they are created from within a `PageData`. Setting `SID` to menu items is optional but you should do so if you want to handle them from menu callbacks ( `FlxMenu` and `VListMenu` will give the actual menu item in the callback function so you can read from it etc )

### Properties
`UID:Int` A unique Int **ID**, **auto-generated** on creation
`SID:String` A unique String **ID**, this is user set
`label:String` The actual text that is displayed
`description:String` Optional description of this item
`selectable:Bool` Whether this menu item is selectable or not
`disabled:Bool` Disabled elements can be selected, but not interacted with
`type:String` Type ID of this item, Check "**Available menu item types**" below
`data:Dynamic` An dynamic object holding data for the various types


## Available menu item types ::


### `label`
Unselectable plain text.



### `link`
Text that can be selected and trigger a functionality. There is special metadata that can be inserted at the beginning of the `SID`. Any special metadata prefix is going to be processed and then removed from the final `SID`
*e.g.:*  An `SID` of`!delete` will become `delete` after initialization

**Prefixes** for `link` that must go at the start of the `SID`::

- `!` : This link will present a **page with a custom question**, confirming the action. e.g. `SID="!delete"
- `#`: This link will present a **popup with a custom question,** confirming the action
- `@`: Links to other Pages. Requests the `FlxMenu` to go to the page with the same name as the `SID`. *e.g:* `SID="@options`, when selected will request to show the page `options`

**No prefix** Any other `SID` with no prefixes will callback the `SID` back to the user callback function normally.



### `slider`
Label text and a number selection from a range. Increments can be custom, so you can choose to increment by 1 or by 0.023 etc.

**Data Object**, you can **WRITE** and **READ** from these fields ::

- `pool:Array<Float>`Stores the range of the selector. **e.g. [0,10] will lock the number selection from 0 to 10*
-  `current:Float` Stores the currently selected number. You can read this value to get what is selected from the slider. **[Default to lowest range]**
- `set:Float` The step increment when menu item gets a `left/right` trigger from controls. **[Default = 1]**


### `toggle`
Label text and a toggle box that has two states, On/Off.

**Data Object**, you can **WRITE** and **READ** from these fields ::
- `current:Bool` The toggled selected state of the item `True/False` **[Default = false]**



### `oneof`
Label Text and a string selection from a pool of available strings to choose from

**Data Object**, you can **WRITE** and **READ** from these fields ::

 - `pool:Array<String>`: The available elements to select from. *e.g. :* `["one","two","three"]`
 - `current:Int`: The Index of the currently selected element from the `pool` array. **[Default = 0]**
 
