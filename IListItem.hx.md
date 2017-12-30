Interface for sprites that can go inside a `VListBase`.


**NOTE** When creating a sprite that implements `VListBase` make sure to declare the `DATA TYPE PARAMETER` as well. It must be the same type as the menu this item will belong to.
*e.g.*
```haxe
class ListElement extends FlxSpriteGroup implements IListItem<String>
{
  // This element item will handle <String> data
}
```
## Interface ::

### `public function setData(data:T):Void`
**Important**, Handles the data pushed from the parent menu. Responsible for making changes to reflect the data.
*e.g. A simple label item will get a String to update the textfield*
### `public function isSame(data:T):Bool`
**Important** Returns true if the parameter `data` is the same as the current `data` this item has. This is used for pooling.
*e.g. Comparing elements on the pool with the new data that needs to be displayed on the list*
### `public function focus():Void`
Visually focus the element.
### `public function unfocus():Void`
Visually unfocus the element. (Resting state) 
### `public var isFocused(default, null):Bool`
Useful flag that is used by the parent menu
### `public var callbacks:String->Void`
Sometimes you might need the list items to push callbacks to the parent menu. `VListNav` autosets this.
### `public function sendInput(inputName:String):Void`
Handles key input that is passed from `VListNav`. Useful for interactive list items, like toggling checkboxes, or pushing left or right to a slider.
- `inputName` can be one of:
  - `left`: Left was pressed
  - `right`: Right was pressed
  - `fire`: Action was pressed
  - `c|0|0`: Mouse Clicked! If the string starts with `c|` means that the mouse was clicked. The next two integers are the **X,Y coords** of the mouse click. *(starting from the item top-left position)* 
