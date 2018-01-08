## Page Data

An object holding menu page information and data for use in `VListMenu` and `FlxMenu`

A **Page** is a collection of [`MItemData`](MItemData.hx) objects (menu items). The page stores the items serially in an `Array` as well as some other metadata information about the page itself, like page Title, Style and behaviors. [`VListMenu`](VListMenu.hx) is responsible for getting page data and creating a menu based on that data.

**See [`MItemData`](MItemData.hx)** for the various menu types a page can hold.

### Use Example

This will create a page with an **SID** of `pageMain`, it will set a title and description to it, in case the menu wants to display them.
**Three** items will be added to the page. A number selector, a toggle and a link. From then, the page object is ready to be passed to a [`VListMenu`](VListMenu.hx)
 or [`FlxMenu`](FlxMenu.hx) which will create a list object representing the data in the page.

```haxe
var page = new PageData("pageMain", {
	title:"Demo Page", 
	desc:"Test page, demonstrating the various menu item types"}
);

page.add("Number selector", {type:"slider", pool:[0, 100], sid:"item_number"});
page.add("Checkbox test", {type:"toggle", sid:"item_toggle"});
page.add("Do something", {type:"link", sid:"item_link"});
```

*The above example when rendered in a [`VListMenu`](VListMenu.hx)* :

![Above example when rendered in VListMenu](https://i.imgur.com/H4u6nt5.gif)


## Functions

### `Constructor`
Creating a PageData, you can pass two optional parameters :

⇒ **`SID:String`** :  The unique string ID of the page. It can be auto-generated but you should give it a name if you want to handle callback data regarding pages

⇒ **`params:Dynamic`** : An object where you can pass many secondary parameters like:

  - `title:String` : Page title, in most cases if a page has a title, it will be displayed
  - `desc:String`: Description, extra data that is handled by the user
  - **Anything else**: Will get copied to the `custom:Dynamic` object, check below for more details


### `add(label, parameters):MItemData`
The main function for adding menu items to the page. With this function you can add any menu item type.

- `label:String` : The text label of the menu item
- `parameters:Dynamic` :  Whatever you put here will be pushed to the`MItemData` Check the [MItemData Wiki Page](https://github.com/johndimi/djFlixel/wiki/MItemData.hx#constructor) for more info about creating menu items.
- `return:MItemData` : The new menu item that was created, in case you need it

### `link(label, SID, description, Callback):MItemData`
Quickly add a `link` to the page,  shorthand call for :
```haxe
add( label, { 
	type : "link", 
	sid : SID, 
	desc : description, 
	callback : Callback
});
```

### `label(labelText):MItemData`
Quickly add a `label`, shorthand call for :
```haxe
add( labelText, { type : "label" });
```

### `addBack(text):MItemData`
Quickly add a `back` button that works in `FlxMenu` and will go back one page when triggered.

  - `text:String` : Display label text, **[Default = `Back`]**


### `get(sid):MItemData`
Gets a menu item by an SID

- `sid:String` : Scan the menu items for the item with this `sid` and return it
- `return:MItemData` : The item found or `NULL` if no such item exists

### `getItemIndexWithField(field,check):Int`
 
 Gets a menu item by searching for a specific field:

- `field:String` : The field of the menu item to check 
-  `check:Dynamic` : The value of the field to check against
- `return:Int` : Item position in the array set of the page. -1 if nothing is found.

*example:*
```haxe
trace( "The index of the first unselectable item is", 
	page.getItemIndexWithField("selectable",false));
```

###  swap(index0, index1)

Swap positions of two menu items in the array set.

 - `index0:Int` :  The index of the first element
 - `index1:Int` :  The index of the second element
 

## Variables / Parameters

- `SID:String` : Unique string identifier, auto-generated of omitted
- `UID:Int`: Unique Int ID, auto-generated
- `title:String`: Title of the page, displayed in the menu, [**optional**]
- `description:String`: Description of the page, handled by user [**optional**]
- `collection:Array<MItemData>` : The actual array that stores all menu items
- `callbacks_item:String->MItemData->Void` : [**optional**] If set the menu will also call this function to handle item callbacks
- `custom:Dynamic`: Stores additional information and custom user parameters mainly for use in an `FlxMenu`. Check below for more information.

### Standard fields inside the `custom` object 

- `width:Float` : Page width for this page only
- `slots:Int` : Menu Slots for this page only
- `styleMenu:Dynamic`: Fields from this object will **override** the current `FlxMenu` menu style. You can just alter a few fields, or create an entirely new style object and put it here. **The object must conform to `StyleVLMenu`**.
- `lockNavigation:Bool`: If true the page cannot send a `back` request *( by pressing the back button )* This is very useful in pages where you need to have an answer.
- `cursorStart:String` : The `SID` of the menu item to always highlight when going into this page
- `initFire:Bool`: If `true`will fire a `change` event on all menu items whenever this page gets onScreen. **Really Useful** when the menu items are attached to a change event listener and you need to initialize them quickly. **NOTE**: you can set an item with `noInit` to skip initialization
