## VListMenu

> `VListMenu` extends >  [`VListNav`](VListNav.hx) extends >  [`VListBase`](VListBase.hx)

A specialized [`VListNav`](VListNav.hx) holding Menu Elements of the `MItemBase` family. It is specialized to support [`PageData`](PageData.hx) objects to offer a more **menu driven** functionality with links,toggles, etc .This list is what [`FlxMenu`](FlxMenu.hx) handles to deliver a multi paged menu system.

On it's own, a `VListMenu` can load and render [`PageData`](PageData.hx) along with all of it's supported menu items from the `MItemBase` family (as customized list items).

Checkout the wiki pages of [`PageData`](PageData.hx) and [`MItemData`](MItemData.hx) for help and info on creating pages.

### Use Example
```haxe
var list = new VListMenu(); 
add(list);
var page = new PageData("pageID", {
	styleMenu : { 
		el_padding : 1, 
		fontSize: 8, 
		color_border:0xFF000000 
	}
});
page.add("- slider (ints)", {type:"slider", pool:[0, 100]});
page.add("- slider (floats)", {type:"slider", pool:[0, 1], inc:0.1});
page.add("- toggle", {type:"toggle"});
page.add("- label", {type:"label"});
page.add("- oneof", {type:"oneof", pool:["one", "two", "three"]});
page.add("- link", {type:"link"});
list.setPageData(page);
list.focus();

```
![Demo with all of the menu types supported](https://i.imgur.com/SAafRAB.gif)

*Above: Quick demo with all of the menu types supported ( Note: No SID and callbacks here )*


## Functions


### `setPageData(page)`
This function replaces `setDataSource(..)`. `VListMenu` only works with `PageData` objects. It sets the data source from the page and also initializes some things, like styles, custom page data and cursor.

- `page:PageData` : A [`PageData`](PageData.hx) object. Check the WIKI/Examples for information on how to create a pagedata object


### `item_updateData(sid,params):Bool`
Search the menu for an menu item with a target `SID` and change its parameters, update the data and sprites *( onscreen and on the pool )*

- `sid:String` : The SID of the menu item you want to alter
- `params:Dynamic` : The new parameters for the menu item. Check [`MItembase`](MItemBase.hx) for what you can put here. 

*e.g.* 
```haxe
/* This will find the checkbox with sid="toggle1" and set its current status to OFF */
list.item_updateData("toggle1",{current:false});
```

### `getCurrentItemData():MItemData`
Returns the current highlighted menu item data.  `null` if no menu item is focused.


### `item_highlight(sid)`
Highlight an item with a target SID. Checks input `sid` against `menuitem.SID`.

- `sid:String` : The SID of the item to focus/highlight



## Variables/Parameters


### `page:PageData`

Pointer to the currently loaded page data `readonly`

### `styleMenu:StyleVLMenu`

Style for the menu, this style object is a super set of `StyleVLBase` and `StyleVLNav`, check `Styles.hx` for more info


