

## What is it

**djFlixel** is a set of tools and helpers for [haxeflixel](https://github.com/HaxeFlixel/flixel) that I created this during the development of my game projects. It can streamline some things, like **loading** and **playing** **sounds**, getting **controls**, connecting to a **game API** and also provide simple tools to quickly **create Menus** and **loading/handling** Tiled **map data** etc.

![djFlixel Logo](https://i.imgur.com/SPdT10O.png)

## How to Install

*  **djFlixel** requires the latest `haxeflixel` version `4.3.0`


*  Install with `haxelib git djFlixel  https://github.com/johndimi/djFlixel dev`




## Quick rundown

`Entry Class`
**djFlixel** provides a class to handle game loading and initializing parameters `MainTemplate.hx`. All you have to do is override that class and declare the initial state and other parameters.
```haxe
class Main extends MainTemplate {
	override function init() {
		FPS = 60; RENDER_HEIGHT = 300; RENDER_WIDTH = 400; ZOOM = 2;
		INITIAL_STATE = State_Boot;
		}
}
```

**`Settings File`**
**djFlixel** uses a JSON file `params.json` to read settings data. It stores some system parameters, like the initial sound volume.This file is read every time the game starts. You can put your own custom data nodes in that file and use it as a general settings file for your game. It is very useful in development, since you can have your game objects read from that JSON file, so you can edit the JSON variables, reload the game, and see the results without recompiling the whole game.

**`include.xml`**
Note that **djFlixel** comes with a project `include.xml` file. It declares some library specific flags but also declares some flixel parameters. This file is automatically included when you call `<haxelib name="djFlixel"/>` in your main `Project.xml` file. *(More info on the wiki)*

**`New Project`**
The best way to set up a new project ready to go is to copy the **template** project folder that sits in the root folder of the library


## Basic System Classes

- **`FLS.hx`** Global system functions (**FL**ixel **S**ystem)
- **`SND.hx`** Static class that offers sound loading and playing
- [**`CTRL.hx`**](CTRL.hx) Static class that offers control handling
- **`SAVE.hx`** Static class that offers game saving/loading functionality

**Featured objects** and tools that provide GUI related objects and utilities :

- **[`FlxMenu`](FlxMenu.hx)** , simple to use , full featured Menu System

- **[`FlxAutoText`](FlxAutoText.hx)**, versatile Autotype with tag support

- Vertical List Menu Family :
  - [`VListBase`](VListBase.hx)
  - [`VListNav`](VListNav.hx)
  - [`VListMenu`](VListMenu.hx)

- Various Sprite and Screen Effects. More info in the examples folder.
  - [`SpriteEffects`](SpriteEffects.hx)

## IN DEVELOPMENT

Please note that the library is in development, some classes might change, documentation isn't present everywhere, this WIKI is incomplete and many classes are not covered etc.

---
Author: John Dimitriadis, <johndimi@outlook.com>, twitter<[@jondmt](https://twitter.com/jondmt)>