## VlistBase
A general purpose list box that handles custom sprites in a **vertical scrollable list**. This base class supports only presenting and scrolling of the elements. Extra functionality is implemented in the extended `VListNav` class.

![imgDemo](https://i.imgur.com/C5MTxb5.gif)

### Features
- Supports two pooling modes for elements going in and out of the view
- On/Off screen with a simple customizable animation
- Customizable parameters with `StyleVLBase`
- Automatic gui arrows indicating overflowing elements.

### How it works 

Creating a `VListBase`, declare the **data type** and **element type** and then provide a data source. That's it. The list is ready to be scrolled up and down using the `scrollUpOne()` and `scrollDownOne()` functions. 
The element data is stored sequentially in an array and will use that data to create elements as needed. All sprites that go inside of the list **MUST** implement interface `IListItem`.Elements that scroll out of the view can be stored in a customizable pooling system to be reused or recycled, *( depending on the pool mode )*


### Child Items
A quick example for a simple item that can go inside a list:
```haxe
class ListElement extends FlxText implements IListItem<String>
{
 public function setData(data:String):Void { 
  text = data;
 }
 public function isSame(data:String):Bool {
  return data == text;
 }
 // Fill the other interface fields ->
 // ..
 // ..
}
```

----
## FUNCTIONS

### `Constructor`

**ObjClass:`Class<T>`**: The class type of the list element types. Needed for instance creation. Constraints: `T:(IListItem<K>,FlxSprite)`, `K` is the Data Type. *e.g. (`String`)*

**X,Y:`Float`** : Screen coordinates to put the list. Note: the list extends `FlxGroup` and it's best to just place it somewhere and not move it then.

**WIDTH:`Float`** : Width of the list, isn't necessarily the same width of the items, as they can have their own width. This is used mainly used in `FlxMenu`

**SLOTS:`Int`** : How many visible elements are going to be displayed on the screen, any more than that will be hidden until the list scrolls to them.

*example* : This will create a list declaring `ListElement` *(a custom sprite that implements `IListItem`)* as the list element type and `String` as the data type.
```haxe
var list = new VListBase<ListElement,String>(ListElement,64,64,120,5)
```

### `setPoolingMode(val:String, reuseMax:Int)`

Sets the pooling mode for scrolling items in and out of the view. There are **three** pooling modes available to set in the first argument.
  - `none` :  No pooling, meaning that items are destroyed as they scroll off the view and created as they scroll into the view.
  - `recycle` : [**DEFAULT**] Have a static length of elements in the pool and recycle them by pushing new data to them when a new element is needed to go into the view. This works best with lists consisting with one item type only. *( It is possible to extend the class and have multiple item types, like `VListMenu`*)
  - `reuse` : Elements that go off-view are stored in a pool in case they need to be reused and go in-view later. The pool is static sized with a maximum size of the `reusemax` parameter **[DEFAULTS to 8]**. When the pool fills up, the oldest elements are destroyed.  If an element is not found in the pool, it is created from scratch.
  
**NOTE** :
  -  You MUST call this right after new() and before setting data !
  - Default pooling mode works just fine, so don't worry about it.
  

### `public function setDataSource(arr:Array<K>)`
Sets the data source for the list. The type of the array must is the same type as the one you initialized the list with. The list is going to be displayed in the order this array is. The individual elements of the array are going to be pushed into the child items when they are needed to come into the view.
*example* :
```haxe
var list = new VListNav<TextBoxElement,String>(ListElement);
var data = [ "one", "two", "three", "four", "five"];
list.setDataSource(data); add(list);
```

### `scrollDownOne():Bool`
Reveals one element at the bottom. Actual elements will go up! Returns if it actually scrolled. False if can't scroll anymore or is currently animating/scrolling and can't scroll yet.


### `scrollUpOne():Bool`
Reveals one element at the top . Actual elements will go down! Returns if it actually scrolled. False if can't scroll anymore or is currently animating/scrolling and can't scroll yet.

### `onScreen(focusAfter:Bool, onComplete:Void->Void)`

![onScreen Demo](https://i.imgur.com/zCRAf7Q.gif)

Animates the elements on screen using parameters found in the `styleB` object.
**Automatically** places the elements to their off positions 
**NOTE**: You don't have to call this function in order for the elements to be visible after adding the list to the screen.

- `focusAfter:Bool` :  True will auto call focus() when the animation sequence is complete. **[Default = true]**
- `onComplete:Void->Void`: Will call this function when the animation sequence is complete. **[Default = null]**




### `offScreen(onComplete:Void->Void)`
![offScreen Demo](https://i.imgur.com/PXEbXt1.gif)
Animates the elements off screen using parameters found in the `styleB` object.
**NOTE**: After all the elements go to their *off position* they will remain hidden until you call `onScreen`

- `onComplete:Void->Void`: Will call this function when the animation sequence is complete. **[Default = null]**


### `public function setViewIndex(ind:Int)`
Instantly sets a new viewing index for the top slot. Taking into account scrolling restrictions etc.
**example** : A value of `0` will set the top slot to be the first element of the data set array.
**example** : A value of `10` in a data set of `length=10,slots=5`, will get restricted and set the first slot to point to the `6'th` element of the data set array.

![ViewIndex](https://i.imgur.com/ya3evDF.png)



### `public function posOffset(X:Float, Y:Float)`
Moves all the children by an offset.
*e.g.* `posOffset(0,10)` moves all child elements by 10 pixels down.


### `public function getMaxElementWidthFromView():Float`
Scans the on screen items and returns the maximum width found among them. This is an utility function and is used by `FlxMenu`

# USER VARIABLES

### `styleB:StyleVLBase`
You can visually customize the list by setting a custom style object to this. *(see `StyleVLBase` for definition)*. Setting a style is **optional** and defaults to a style defined in `Styles.hx`. Make sure you do this before setting data with `setDataSource()`

**TIP** : You can quickly get a copy of the default style by calling `Styles.newStyleVLBase()` and then you can override the individual fields.

### `flag_InitViewAfterDataSet:Bool`
Whenever you call `setDataSource()` the list updates the view and renders the elements. If you set this to `false` it will skip rendering/initializing the elements.
Rarely used and is used internally with `FlxMenu` where this needs it to be false.  [Defaults to true]

### `flag_overflow:Bool` **[READONLY]**
True if there are more elements than there are slots.
