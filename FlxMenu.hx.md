## FlxMenu

A multi-page menu system that can hold various Menu Item Types. Simple to use and customizable.

![](https://i.imgur.com/exQd3eF.gif)

### FEATURES

- Animating pages in and out
- Animated Header Text
- Easy to use `callbacks` for handling page events and menu item events
- Fully customizable
- Popup Questions for Link Confirmations *(i.e. YES/NO when firing a button)*

### HOW IT WORKS

Have a look at [`VListMenu`](VListMenu.hx) and [`PageData`](PageData.hx) as they are the building blocks of `FlxMenu`, it works as a server/organizer of the different menus.

#### PAGE HISTORY

`FlxMenu` comes with a simple history stack, so you can navigate through it easily. e.g. `goBack()` goes back one page, `goHome()` goes to the root of the stack.

<img src="https://i.imgur.com/9t7InzT.png" width=400>

#### OPENING/CLOSING

Creating and adding an `FlxMenu` to the state will not make it visible. You need to call `open()` to make it appear! Also by calling `close()` you can animate it to disappear .

#### FOCUS

`FlxMenu` needs input focus to capture user input. By default when you call `open()` input focus is given to it. But you can choose not to, and call the specific functions `focus()` `unfocus()` 


#### PAGE DATABASE

`FlxMenu` works with static pages as well as `dynamic` pages. If your menus are predefined it is best to pre-declare them all and add them in the menu for easy retrieval with `FlxMenu.newPage()` which returns a `PageData` object (for you to manupulate ) and adds it to the database.


#### CONFIRMING SELECTIONS

`FlxMenu` Offers a simple way to confirm actions using a **popup** menu. to use this on `links` you must add the prefix `#` in the SID of the link.
*e.g. `item.SID="#quit"` will generate a popup  and will fire `quit` if yes.*


![](https://i.imgur.com/ZE01264.gif)


### USE EXAMPLE

Just to get an idea, a very simple minimal menu with callback handling:

```haxe
// First create a pagedata declaring menu items
var page = new PageData();
page.link("START GAME","start"); // Label, ID
page.link("QUIT","quit");

// Create the menu object
var menu = new FlxMenu(); // Will use default style
menu.callbacks = function(id,data,item){
  if(id=="fire" && data=="start"){
	startGame();
  }
   else if(id=="fire" && data=="quit"){
	quitGame();  
  }
}
add(menu);
// Tell the menu to open and show this page.
menu.open(page);
```
#### FOR MORE EXAMPLES

- Checkout the `examples/FlxMenu` directory on the project
- Checkout the [djFlixel Demo HERE](http://johndimi.itch.io/djflixel-tools)


## FUNCTIONS

### `Constructor()`

`FlxMenu` extends `FlxGroup` so it's initial position should be set in stone by declaring the coordinates and width. **NOTE** that all menus have `scrollFactor` set to `0,0`

- `X:Float`: X coordinates to place the menu
- `Y:Float`: Y coordinates to place the menu
- `Width:Float`: If `0` will autogenerate from `X` to the rest of the screen. If `<0` will autogenerate from 'X' to the rest of the screen minus 'X'
- `Slots:Int`: Number of slots for visible elements the pages will have. **Note** that any page can override this setting


### `open(page,autoFocus)`

Open the Menu, optionally show a page

- `page:OneOfTwo<String,PageData>` : If you specify a page, it will goto that page, If `NULL` it will show the previous page it was before closing
	- `string` : PAGEID and it MUST exist in the database
	- `PageData` : Dynamic Pagedata

- `autoFocus:Bool`:  Should if give input focus to the menu

### `close(rememberState)`

Closes the menu and loses input focus

- `rememberState:Bool` : If true, then when you call `open()` the current selected item will be selected, also the history will not be erased


### `goto(Page,searchHistory)`

Go to a Page. Either a pre-declared static page or dynamic pagedata. Opens the menu but doesn't focus it.

- `Page:OneOfTwo<String,PageData>` : Either the **SID** of a pre-defined page, or a **dynamic page** object.
- `searchHistory:Bool` :
	- If **False** will append the age to the history, regardless if it exists already. 	
	- If **True** will search the history and if found will go back to the page

### `focus()`

Give Input Focus

### `unfocus()`

Lose input Focus

### `goBack()`

Go back one page on the history

### `goHome()`

Go to the first page on the history.

### `applyMenuStyle(styleMenu,styleHeader)`

Quickly apply a `StyleVLMenu` object to the menu and a header style object the header.

- `styleMenu:StyleVLMenu` : You can set some fields to override the default style
- `styleHeader:styleHeader` : You can set some fields to override the default style

Checkout [Styles.hx](Styles.hx) for more info on styling. `styleHeader` is defined locally in `FlxMenu`

> TODO, until then check the FlxMenu.hx comments for more info

### `item_highlight(SID)`

Highlight an item with a target SID

- `SID:String` : The SID of the menu item to highlight, must exist in the current menu

### `item_get(pageSID,itemSID)`

Retrieve the menu item data from a page, searches the page database for the item
- `pageSID:String` - The PAGE SID the item belongs to 
- `itemSID:String` - The SID of the item to search for
- `return:MItemData` - The Item found or `null`

### `item_updateData(pageSID,itemSID,parameters)`

Update the data on an item, alters Data and updates Visual, The item doesn't have to be on the current page it will search and alter it in the pages database.

- `pageSID:String` - The PAGE SID the item belongs to 
- `itemSID:String` - The SID of the item to search for
- `param:Dynamic` - The New Data, e.g. { label:"NewLabel", disabled:false, current:0 } **note** note: will work with fields inside the item.data as well
