## Sprite Effects

Various real-time animated effects that are applied on a bitmap.

- Effects can be **stacked**
- Includes a set of **predefined customizable** effects
- Ability to **Add/Remove** effects on the fly



## **Wave**

![Wave effect](https://i.imgur.com/wyDacha.gif)

Waves the sprite horizontally 

**ID** = `wave`

Parameters:

- `width:Int` :  Width of the wave **in Pixels**
- `height:Int`:  Frequency of the wave 
- Plus **extra parameters**, see below




## **Dissolve**

![Dissolve Effect](https://i.imgur.com/UdoXlr7.gif)

Box dissolve off/on the sprite.

**ID** = `dissolve`

Parameters:

- `open:Bool` : If **true** it will start in reverse, building the image
- `random:Bool` : If **false** the tiles will be revealed in sequence
- `size:Int` : Dissolve rectangle size
- `color:Int` : Color to dissolve to, defaults to transparent
- Plus **extra parameters**, see below




## **Chroma Split**

![Chroma Split](https://i.imgur.com/mXxHMCC.gif)

Chroma split like effect with customizable colors:

**ID** = `split`

- `width:Int` : Max offset width
- `color1:Int` : Color of the left split
- `color2:Int` : Color of the right split
- Plus **extra parameters**, see below



## **Noise Line**

![NoiseLine](https://i.imgur.com/jJ7h9GN.gif)

**ID** = `noiseline`

Parameters:

- `w0:Int` : Min width of the wave
- `w1:Int` : Max width of the wave
- `h0:Int` :  Line Height
- `h1:Int` : Max Line Height **( applies if FX1 | FX2 )**
- `FX1:Bool` :  If **true**, RANDOM Height, from h0 to h1
- `FX2:Bool` : MATCH **height** to the tween, **YOU MUST HAVE SET time>0** , h0 doesn't matter
- Plus **extra parameters**, see below



## **Noise Box**

![NoiseBox](https://i.imgur.com/ZzPz3zN.gif)

**ID** = `noisebox`

Parameters:

- `w:Int` : Size of the noise box


- `j1:Int` : Jitter distance start
- `j2:Int` : Jitter distance end, Set to same value as **j1** for no animation
- Plus **extra parameters**, see below

## **Blink**

![Blink](https://i.imgur.com/KWWgMrP.gif)

**ID** = `blink`

**Parameters**:

- `open:Bool` : If true will reveal if false, will reverse


- Plus **extra parameters**, see below

## **Mask**

Punches a hole or reverses alpha to the effect stack

ID = `mask`

**Parameters**:

- `colorBG:Int` : Color of the inverted alpha, *(black)*
- `colorMask:Int` : Turn this color to alpha 0, Only active if flag **all** is false
- `all:Bool` : If true, then all colored pixels will turn to alpha 0




## **Extra Parameters**

Some effects have additional extra parameters regarding times and tweens. Be sure to actually check the code/comments of `SpriteEffects.hx` to see which effects support what fields. :sweat_smile:

- `time:Float`: Time to complete a tween cycle
- `delay:Float`: Delay the tween start
- `ease:String`: String name of an `FlxEase` to use *(e.g. "quadOut")*
- `run:Int`: How many times to repeat the effect, **-1** for infinite
- `ttype:Int`:  Tween Type ( PERSIST : **1**, LOOPING : **2**, PINGPONG : **4**, BACKWARD : **16** )

---

## Functions

#### `Constructor`
Takes 2 parameters

- `im:FlxGraphicAsset`: Image source to use as source
- `sheet:Dynamic`: If you want to load a tile portion of the source image :;
  - `tw:Int` : TileWidth 
  - `th:Int` : TileHeight
  - `frame:Int` : The frame to get


#### `addEffect(effect,params,callback):SpriteFX`

You can add multiple effects and they will be pushed to a stack, so ordering is important. If an effect has a set time of executions, then `callback` will be called. It returns the actual `spriteFX` object if you want to remove it later.

- `effect:String` : Effect ID to add, **Check above for the effect list**
- `params:Dynamic`: Custom parameters to customize the effect
- `callback:Void->Void` : Will be called after the effect finishes


#### `removeEffect(effect)`

If you captured the effect, you can pass it to this list to destroy it.

- `effect:SpriteEffect` : The sprite object to remove from the stack


#### `removeEffectID(id)`

When you are adding effects you can set a custom string field in the parameters named **`id`** Once you give it a name, you can call this function to remove the effect from the stack. This way you don't have to capture the effect and it's faster.  **BE CAREFUL** , make sure the `id` is unique.

Also if you use call this with `all` as parameter, it will remove ALL the effects.

- `id:String `: ID of the effect to remove, or `all` to remove them all

## Variables

#### `FREQ:Float`
How often the updates will take place, you can set directly set this variable *(be careful)*,
1/FPS is a good guide. Defaults is 0.08
