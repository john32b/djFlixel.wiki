![djFlixel Logo](https://i.imgur.com/SPdT10O.png)

**djFlixel** is a set of tools and helpers for [HaxeFlixel](https://github.com/HaxeFlixel/flixel). 

![work in progress](https://i.imgur.com/EPg9o3t.png)

**PLEASE NOTE** : The wiki doesn't offer documentation for everything and some parts might not be complete !

---

## How to Install

This will install the latest stable version 0.3 :

>`haxelib git djFlixel  https://github.com/johndimi/djFlixel`

You can install the `dev` version with :

>`haxelib git djFlixel  https://github.com/johndimi/djFlixel dev`

**Requirements** 
  - `haxeflixel` version `4.3.0`
  - `haxe 3.4.0`

**Targets**

Currently **`djFlixel`** components are tested and work in `flash` and `desktop` builds. `HTML5` target is buggy on most of it and some features don't even work *(like bitmap effects)*


## Quick rundown 

### Program Entry Class

**djFlixel** comes with a helper class used to initialize the program `MainTemplate.hx`.  All you have to do is override it and declare the initial state and other parameters there. e.g. :

```haxe
class Main extends MainTemplate {
  override function init() {
    RENDER_HEIGHT = 300; RENDER_WIDTH = 400; FPS = 60; ZOOM = 2;
    INITIAL_STATE = State_Boot;
  }
}
```
> This is completely **OPTIONAL**, you can still use the normal flixel way of initializing the program. But overriding the `MainTemplate` offers some extra initialization needed for some djFlixel components.

### Settings File :

**djFlixel** uses a JSON file `params.json` to store and read user data and some system parameters, like the initial sound volume. (*File is in assets/data/params.json*). When the game loads, the JSON file is read, parsed to an object and passed to a global variable for immediate access in `FLS.JSON`

This file is read every time the game starts. You can put your own custom data nodes in that file and use it as a general settings file for your game. It is very useful in development, since you can have your game objects read from that JSON file, so you can edit the JSON variables, reload the game, and see the results without recompiling the whole project again.

[Project.xml](Project.Xml)

### Creating a new Project

The best way to set up a new project with djFlixel ready to go is to copy the **template** project folder that sits in the root folder of the library and then rename it to whatever you want.


## Classes Documentation

- [**`FLS.hx`**](FLS.hx) - Global system functions (**FL**ixel **S**ystem), *Handles other djFlixel classes*
- [**`SND.hx`**](SND.hx) - Static class that offers sound loading and playing
- [**`CTRL.hx`**](CTRL.hx) - Static class that offers control handling
- **`SAVE.hx`** - Static class that offers game saving/loading functionality
- **[`Project.xml`](Project.xml)** - djFlixel specific defines and infos.

### Featured objects  and tools :

- **[`FlxMenu`](FlxMenu.hx)** , simple to use , full featured Menu System

- **[`FlxAutoText`](FlxAutoText.hx)**, versatile Autotype with tag support

- Vertical List Menu Family :
  - [`VListBase`](VListBase.hx)
  - [`VListNav`](VListNav.hx)
  - [`VListMenu`](VListMenu.hx)

- Various Sprite and Screen Effects. More info in the examples folder.
  - [`SpriteEffects`](SpriteEffects.hx)


### TODO, MORE DOCS.
---
Author: John Dimitriadis, <johndimi@outlook.com>, twitter<[@jondmt](https://twitter.com/jondmt)>
