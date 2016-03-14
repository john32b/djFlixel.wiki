## Controls Static Class

####[CLICK HERE FOR FLASH DEMO](http://johndimi.github.io/djFlixel/examples/ControlsDemo.swf)

You can access this from everywhere in your codebase
with the static class `Controls`

### Features

* Unified controls for Keyboard and Gamepads. Single function call, checks all inputs.
* Directions check Analog + DPAD + Arrows + Wasd, all at once
* Cursor like input behavior for menus and such.

This helper class is using the 360 controller layout as the master template for checking the controls in the game.
Meaning that in the gamecode, __regardless if a controller is present or not__ you will need to check by __Gamepad ID's__
And those ID's are auto-translated to keyboard keys as well.

### How to use

First thing you should do is initiate the static class by calling `init()`. This is mostly for initializing the gamepad if present.

You can check a simple press by calling one of:
```
    Controls.pressed( ID );
    Controls.justPressed( ID );
    Controls.justReleased( ID );
```

The ID of the button to check is one of:
```
Controls.[X, Y, A, B, START, SELECT, LB, RB, UP, DOWN, LEFT, RIGHT ];
```

_Example, this will check for the A button:

```
Controls.pressed ( Controls.A ); 
```

#### Keyboard Controls
The default keyboard controls are automatically mapped.
* __[J] [K] [L] [I]__ for the A,B,X,Y face buttons
* __[WASD] or [ARROWS]__ for the direction
* __[SHIFT] [CONTROL]__ for the LB, RB
* __[SPACE] [ENTER]__ for Select and Start

_eg_ When you check for __Controls.A__ button, the keyboard __[K]__ button is automatically checked also.


#### CURSOR CONTROL

Sometimes you want to have a repeat delay on the input, meaning that if you keep pressing a direction. It will fire once, then wait for a bit, then will start firing at intervals. Just how the cursor would do when you are writing on the keyboard.

__Getting cursor input is a bit different__

On your `update()` function use this:

```
switch(Controls.CURSOR_DIR()) {
    case Controls.UP:    // ...
    case Controls.DOWN:  // ...
    case Controls.LEFT:  // ...
    case Controls.RIGHT: // ...
}

```
