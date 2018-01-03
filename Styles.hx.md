## Styles.hx

Static class helpers and templates for quickly applying styles to `FlxText` and the Vertical List family objects ([`VListBase`](VListBase.hx), [`VListNav`](VListNav.hx), [`VListMenu`](VListMenu.hx))

## Style Templates

### `TextStyle`
Holds some standard text style parameters, used with `applyTextStyle` to quickly style an `FlxText`

- `font:String` : Font asset
- `fontSize:Int` : Font size
- `color:Int` : Font color
- `color_border:Int` : Color for the border. ( Will not set a border if this is not defined )
- `border_size:Int` : The depth of the shadow/border in pixels.  ( `Null` or `-1` to autocalculate the border size based on the fontsize )

### `StyleVLBase`

Holds style parameters for a [`VListBase`](VListBase.hx)
> Todo, check the file comments for more info


### `StyleVLNav`

Holds style parameters for a [`VListNav`](VListNav.hx)
> Todo, check the file comments for more info

### `StyleVLMenu`
Holds style parameters for a [VListMenu](VListMenu.hx)
> Todo, check the file comments for more info


## Functions


### `applyTextStyle(flxText,style):FlxText`

Apply a `TextStyle` object style to a `Flxtext`

- `flxText:FlxText` The text object to alter the style
- `style:TextStyle` : The text style to apply
- `returns` the `FlxText` in case you need it

*example, code and result:*

![TextStyle Test Demo](https://i.imgur.com/5Pq9Pwk.png)

```haxe
var text = new FlxText(100, 100, 0, "djFlixel Styles.hx");
var textStyle:TextStyle = {
	fontSize:16,
	color:0xFFBFBFBF,
	color_border:0xFF792222
};
Styles.applyTextStyle(text, textStyle);
add(text);
```


### `applyTextBorder(flxText,borderColor,size)`

Quickly apply a border of a specified **color** and **size** to an `FlxText`. This function will apply `FlxTextBorderStyle.SHADOW` for the border

- `flxText:FlxText` The text object to alter the style
- `borderColor:Int` The border color to apply
- `size:Int` The border size in pixels.
- `returns` the `FlxText` in case you need it


### `newStyleVLBase()`
Returns a **copy** of the default `StyleVLBase` style.

### `newStyleVLNav()`
Returns a **copy** of the default `StyleVLNav` style.

### `newStyleVLMenu()`
Returns a **copy** of the default `StyleVLMenu` style.
