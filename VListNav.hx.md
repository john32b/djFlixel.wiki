
## VListNav

`VListNav` *extends* [`VListBase`](VListBase.hx) and adds navigation and interaction to the menu items.

![imgDemo](https://i.imgur.com/8zCJSTY.gif)

### Features
- User customizable **cursor**
- Scroll with edge **padding** *(Scrolls before the cursor reaches the edge)*
- Simple **callbacks** for when elements are being focus or fired
- Automatic **control navigation** using **keyboard/joystick** and **mouse**

### How it works 
Use it exactly as you would use a `VListBase` and once you add it on the state, call `focus()` to give the list input focus. You can attach a callback to `callbacks` to read events, like an item being focused etc.
*example:*
```haxe
var list = new VListNav<ListElement,String>(ListElement, 24, 24);
var data = [ "one", "two", "three", "four", "five", "six"];
list.setDataSource(data);
add(list);
list.focus(); // <-- Give it input focus
```

## Child Items
Since all the list items are customized objects, they are responsible for visually indicating that they are `focused` or `resting` etc. Checkout the `IListItem`interface. 
**ALSO** Note that the child elements can get input status messages from the list in the `sendInput()` function
```haxe
class ListElement extends FlxText implements IListItem<String>
{
 public function focus():Void {
  color = 0xFFFF0000;
 }
 public function unfocus():Void {
  color = 0xFFFFFFFF;
 }
 public function sendInput(inputName:String) {
  trace('List Item got "$inputName"');
 }
 public function setData(data:String):Void { 
  text = data;
 }
 public function isSame(data:String):Bool {
  return data == text;
 }
 // Fill the other interface fields ->
 // ..
}
```

## Controls
`VListNav` uses `CTRL.hx` for reading controls as well as the mouse. Navigating through the elements is done by 

- **WASD** to choose, **K** to select, **J** to go back
- **Cursor keys** to choose, **X** to select, **Z** to go back
- XBOX360 **controller**, or compatibles, **(A)** to select, **(X)** to go back
- Using the **mouse**, **pointing** to select ,**clicking** to select


## Functions

### `focus()`
Start listening to inputs.

### `unfocus()`
Stop listening to inputs.

### `cursor_setSprite(sprite:FlxSpite, Offset:Array<Int>)`
Set a custom cursor sprite, Depending on `alignment` set on the `styleB` it will be placed either left or right of the elements.
**sprite** : The sprite to use as a cursor, it can be whatever, e,g. a `FlxText` obhect
**Offset**: **[OPTIONAL]** The list will try to align the sprite vertically to the element, but if you want you can adjust the final positioning by applying an offset to the resting position. Place the offsets in this array in this format **[Xoffset,YOffset]**

## Variables

### `styleNav:StyleVLNav`
Setting a style is optional and defaults to a style defined in Styles.hx. This extends `StyleVLBase` meaning that this object holds all the style information for both `VListBase` and `VListNav`. There are a few things more you can customize in this extended style object, check `Styles.hx` for more information.

TIP : You can quickly get a copy of the default style by calling Styles.newStyleVLNav() and then you can override the individual fields.

### `callbacks:String->K->Void`
Push status messages involving the menu and menu items. The second parameter can be `null` if the status message doesn't involve a list item.

**Message**
- `back` : The Back button was pressed.
- `start`: The Start button was pressed.
- `tick`: General purpose, something was changed or new element selected. useful for playing sounds etc.
- `focus`: A list item was just focused. The Second Parameter `<K>` is the item data that was focused
- `fire`: A list item was just triggered *(user press a button on it)*. The Second Parameter `<K>` is the item data that was triggered/fired

*example:*
```haxe
list.callbacks = function(message:String, item:String){
	switch(message){
	case "focus":
	 trace('This item was just focused -> $item');
	case "fire":
	 trace('This item was selected -> $item');
	default:
	}
};
// Output : 
// This item was just focused -> one
// This item was just focused -> two
// This item was just selected-> two
// ..
// ..
```

### `flag_use_mouse:Bool`
Enables mouse interaction with the list and list items

### `flag_wheel_scroll:Bool`
If true will try to scroll up and down using the mouse when the wheel is turned while the cursor is inside the list area

### `flag_simple_fire:Bool`
**[DEFAULT = true]** 
  - **True**: Will push fire events everytime an element is triggered
  - **False**: Will send the fire event to the list item and that will be responsible for firing back the fire event. 
      This is to support more complex items, like **disabled** menu items used in `FlxMenu`

### `cursor:FlxSprite` **[READONLY]**
The cursor sprite (if any) sometimes useful if you want to do extra things with it
