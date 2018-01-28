# Project.xml

`djFlixel` comes with it's own project settings `xml` file that preemptively sets some general `flixel` defines so you don't have to do so in the game's `project.xml`

>**TIP**: Have a look at the file `/djflixel/include.xml` to see what's been defined there and then skip those things.
>**FUTURE** : Have djFlixel define everything flixel related so you will only declare the minimum amount of things in the game's `project.xml` file

## CUSTOM DEFINES

`djFlixel` supports some custom defines in the game's `project.xml` file, and uses them to initialize some components. **IMPORTANT** : set these defines **BEFORE** loading the `djFlixel` library.

#### Embedding ICON Assets :

In order to load the **standard djFlixel Icon Sets** to be used with `FlxMenu` or for custom use, you MUST declare which **icon size** to load in `project.xml`.  Currently there are four icon sets available, I believe they should fit most pixel-sized games. But it can be expanded upon.
![](https://i.imgur.com/R01F4nb.png)

- `<set name="DJFLX_ICONS_8"/>`
- `<set name="DJFLX_ICONS_12"/>`
- `<set name="DJFLX_ICONS_16"/>`
- `<set name="DJFLX_ICONS_24"/>`

#### Embedding UIButton Assets :

Loads the background button image assets to be used in `UIButton.hx` class. Comes in twi sizes, 24x24 and 32x32 pixels.

![](https://i.imgur.com/jKo8sFc.png)

- `<set name="DJFLX_UIBTN_24"/>`
- `<set name="DJFLX_UIBTN_32"/>`

#### EXTERNAL_LOAD

Only works on `flash` targets. If set, makes it possible to re-load some assets at runtime, so you don't have to recompile the whole project to test things out.
The main program parameters file `params.json` is declared as a dynamic asset so you can put your game variables there, it's accessible through `FLS.JSON` object which is the parsed JSON file.

Add  `FLS.debug_keys();` in the state's `update()` function, to listen for the key `F12` which will reload all files declared as dynamic, and reset the current state.

- `<haxedef name="EXTERNAL_LOAD"/>`

#### NEWGROUNDS API
Enable Newgrounds support, it also auto includes the flash lib object.
**Documentation TODO**, More on 0.4 version
- `<set name="NEWGROUNDS"/>`


#### TROPHIES 
Enables Trophy support in use with the `ApiOffline` and online APIs
**Documentation TODO**, More on 0.4 version
`<haxedef name="TROPHIES"/>`


#### FLASHONLINE
Enables URL protection and some online API capabilities
**Documentation TODO**, More on 0.4 version
`<haxedef name="FLASHONLINE"/>`


## GENERAL TIPS


### Including FONTS
```xml
<assets path="assets/fonts">
    <font path="MOZART.ttf" id="font/mozart"/>
</assets>	
```

### Including Sounds
```xml
<assets path="../assets/sounds" rename="sounds" embed="true">
    <!-- 
    - Will only include this sound and ignore all others.
    - New id means it can be accessed with FlxG.sound.play("fx2") 
    -->
    <sound path="fx2.mp3" id="fx2" /> 	
                                        
</assets>
```
You can then play included sounds with `SND.play(soundID)`. More on sounds in the [SND](SND.hx) page

