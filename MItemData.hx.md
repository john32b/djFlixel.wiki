## Menu Item Data

Data representation of menu items that go inside a `PageData`. This is just the data portion, the sprite object family `MItemBase` is going to create Sprites representing the data and it will live inside a `VListNav` object.

Setting `SID` to menu items is optional but you should do so if you want to handle them from menu callbacks ( `FlxMenu` and `VListMenu` will give the actual menu item in the callback function so you can read from it etc )


## Properties

- `UID:Int` A unique Int **ID**, **auto-generated** on creation
- `SID:String` A unique String **ID**, this is user set
- `label:String` The actual text that is displayed
- `description:String` Optional description of this item
- `selectable:Bool` Whether this menu item is selectable or not
- `disabled:Bool` Disabled elements can be selected, but not interacted with
- `type:String` Type ID of this item, Check "**Available menu item types**" below
- `data:Dynamic` An dynamic object holding data for the various types. You can **read from this object** and get the field you need.


## Functions

### `Constructor()`

Creating a Menu Item can be done directly but it is preferred to do so with from a `PageData`, since it will also append the menuItem to the page. The constructor takes two parameters :

  - `label:String` : The actual text that is displayed, sets the `label` field
  - `parameters:Dynamic` : Here goes definition about what type of menu item to create. the `type` field here is mandatory and every type has various other fields that can read and set data from. Check below for more information.

*example:*
```haxe
/* Creates a checkbox */
var item = new MItemData("Sound Status", {
	type:"toggle", 
	current:true, 
	sid:"id_snd",
	desc:"Toggle sound"
});
```

## Item types and parameters fields in the constructor

**NOTE** : All types have these **extra parameters in common** that you can declare in the `parameters` object in the constructor

- `desc:String` => will be written to `MItemData.description`
- `disabled:Bool` => will be written to `MItemData.disabled`
- `selectable:Bool` => will be written to `MItemData.selectable` 
- `sid:String` => will be written to `MItemData.SID`
- `type:String` => will be written to `MItemData.type`
- `noInit:Bool` => if true, this item will not fire on pages with `initFire` enabled
- **ANYTHING ELSE** => will be copied to `MItemData.data` field so you can add custom fields that you can retrieve later.

---

### `type : "label"`
Unselectable plain text.

**Extra Parameters** :: NONE

---

### `type : "link"`
Text that can be selected and trigger a functionality. There is special metadata that can be inserted at the beginning of the `SID`. Any special metadata prefix is going to be processed and then removed from the final `SID`
*e.g.:*  An `SID` of`!delete` will become `delete` after initialization

⇒  **Prefixes** for `link` that must go at the start of the `SID`::

- `!` : This link will present a **page with a custom question**, confirming the action. e.g. `SID="!delete"
- `#`: This link will present a **popup with a custom question,** confirming the action
- `@`: Links to other Pages. Requests the `FlxMenu` to go to the page with the same name as the `SID`. *e.g:* `SID="@options`, when selected will request to show the page `options`

⇒ **No prefix** Any other `SID` with no prefixes will callback the `SID` back to the user callback function normally.

**Extra Parameters** ::

- `callback:Void->Void` : If set will call this function when triggered

---

### `type : "slider"`
Label text and a number selection from a range. Increments can be custom, so you can choose to increment by 1 or by 0.023 etc.

**Extra Parameters** :: 

- `pool:Array<Float>`Stores the range of the selector. **e.g. [0,10] will lock the number selection from 0 to 10*
-  `current:Float` Stores the currently selected number. You can read this value to get what is selected from the slider. **[Default to lowest range]**
- `step:Float` The step increment when menu item gets a `left/right` trigger from controls. **[Default = 1]**
-  `loop:Bool` if true then the value will loop at the limits

---

### `type : "toggle"`
Label text and a toggle box that has two states, On/Off.

**Extra Parameters** :: 

- `current:Bool` The toggled selected state of the item `True/False` **[Default = false]**

---

### `type : "oneof"`
Label Text and a string selection from a pool of available strings to choose from

**Extra Parameters** :: 

 - `pool:Array<String>`: The available elements to select from. *e.g. :* `["one","two","three"]`
 - `current:Int`: The Index of the currently selected element from the `pool` array. **[Default = 0]**
 -  `loop:Bool` if true then the value will loop at the limits
