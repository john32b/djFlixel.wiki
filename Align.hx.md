# Align
Static class with helper functions to quickly align sprites to guides and other sprites.

#### Functions:
* **[Align.screen](#screen-obj-alignx-aligny-padding-)**
* **[Align.left](#left-obj-guide-offsetx-offsety-)**
* **[Align.right](#right-obj-guide-offsetx-offsety-)**
* **[Align.up](#up-obj-guide-offsetx-offsety-)**
* **[Align.down](#down-obj-guide-offsetx-offsety-)**
* **[Align.downCenter](#downcenter-obj-guide-offsety-)**
* **[Align.inLine](#inline-x-y-width-elements-align-padding-)**
* **[Align.inVLine](#invline-x-y-height-elements-align-padding-)**
* **[Align.inLineCenterBelow](#inlinecenterbelow-elements-guide-offsetx-offsety-)**

## screen( obj, alignX, alignY, padding )
Aligns an object using the screen viewport as a guide
* **obj**:`FlxObject` The object to be aligned
* **alignX**:`String`, X Axis screen alignment one of `center,left,right,none`
* **alignY**:`String`, Y Axis screen alignment one of `top,center,bottom,none`
* **padding**:`Float`, Optional padding from the edges in pixels
* **return**:`FlxObject` Returns the object aligned

## XAxis( obj, guide, type, offset )
Aligns an object Horizontally using another object as a guide

![XAxis](https://i.imgur.com/FCujGWw.png)
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **type**:`String` center | left | right
* **offset**:`Float` Optional Offset in pixels, will be added to the final position

## YAxis( obj, guide, type, offset )
Aligns an object Verically using another object as a guide

![YAxis](https://i.imgur.com/6Lau5ho.png)
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **type**:`String` top | center | bottom
* **offset**:`Float` Optional Offset in pixels, will be added to the final position


## left( obj, guide, offsetX, offsetY )
Places an object at the left of another object
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **offsetX**:`Float` Optional Offset in pixels, will be added to the final X position
* **offsetY**:`Float` Optional Offset in pixels, will be added to the final Y position
* **return**:`FlxObject` Returns the object aligned

## right( obj, guide, offsetX, offsetY )
Places an object at the right of another object
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **offsetX**:`Float` Optional Offset in pixels, will be added to the final X position
* **offsetY**:`Float` Optional Offset in pixels, will be added to the final Y position
* **return**:`FlxObject` Returns the object aligned

## up( obj, guide, offsetX, offsetY )
Places an object above another object
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **offsetX**:`Float` Optional Offset in pixels, will be added to the final X position
* **offsetY**:`Float` Optional Offset in pixels, will be added to the final Y position
* **return**:`FlxObject` Returns the object aligned

## down( obj, guide, offsetX, offsetY )
Places an object below another object
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **offsetX**:`Float` Optional Offset in pixels, will be added to the final X position
* **offsetY**:`Float` Optional Offset in pixels, will be added to the final Y position
* **return**:`FlxObject` Returns the object aligned

## downCenter( obj, guide, offsetY )
Places an object below another object and centers it in the middle of it 

![downCenter demo](https://i.imgur.com/Mwa7tYa.png)
* **obj**:`FlxObject` The object to be aligned
* **guide**:`FlxObject` The object to use as a guide
* **offsetY**:`Float` Optional Offset in pixels, will be added to the final Y position
* **return**:`FlxObject` Returns the object aligned


## inLine( X, Y, Width, Elements[], Align, Padding )
Aligns a set of objects on an horizontal line.
* **X**:`Float` Line X coordinates
* **Y**:`Float` Line Y coordinates
* **Width**:`Float` Width of the line. ( **0** to autoset width from X to the rest of the screen ) ( **-1** for a screen centered line )

![](https://i.imgur.com/s9jl8cb.png)
* **Elements**:`Array<FlxObject>` An Array with the elements to be aligned. It can be just one element
* **Align**:`String` Type of alignment. Supported : `center, left, right, justify`
* **Padding**:`Float` How much padding in pixels between the elements
* **return**:`FlxObject` Returns the object aligned

![](https://i.imgur.com/K7CVmmK.png)
![](https://i.imgur.com/fHwnD2u.png)

## inVLine( X, Y, Height, Elements[], Align, Padding )
Aligns a set of objects on a Vertical line.
* **X**:`Float` Line X coordinates
* **Y**:`Float` Line Y coordinates
* **Height**:`Float` Height of the line. ( **0** to autoset width from Y to the rest of the screen ) ( **-1** for a screen centered line )
* **Elements**:`Array<FlxObject>` An Array with the elements to be aligned. It can be just one element
* **Align**:`String` Type of alignment. Supported : `center, top, bottom, justify`
* **Padding**:`Float` How much padding in pixels between the elements
* **return**:`FlxObject` Returns the object aligned


## inLineCenterBelow( elements[], guide, offsetX, offsetY )
Center align a set of elements in a horizontal line that is below another object. This is a shortcut call of inLine(..)
* **Elements**:`Array<FlxObject>` An Array with the elements to be aligned. It can be just one element
* **guide**:`FlxObject` The object to use as a guide
* **offsetX**:`Float` Optional Offset in pixels, will be added to the final X position
* **offsetY**:`Float` Optional Offset in pixels, will be added to the final Y position
* **return**:`FlxObject` Returns the object aligned