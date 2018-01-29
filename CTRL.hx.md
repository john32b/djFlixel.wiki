## CTRL 

Static class helper for **Input Functionalities**, you can access this from anywhere in your codebase. Offers a simple and standard way of quickly getting control input.

### Features

* Unified controls for **Keyboard** and **Gamepads**. Single function call, checks all inputs.
* Directions check Analog + DPAD + Arrows + WASD, all at once
* Cursor like input behavior for menus and such.

This helper class is using the 360 controller layout as the master template for checking the controls in the game. Meaning that in the gamecode, __regardless if a controller is present or not__ you will need to check by __Gamepad ID's__. *e.g. ( Checking for Button (B) will check for the XBOX button (B) AND keyboard [K] )*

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
* `[J] [K] [L] [I]` ==> `A,B,X,Y` face buttons
* `[WASD]` or `[ARROWS]` ==> for directions
* `[SHIFT] [CONTROL]` ==> for the `LB, RB` buttons
* `[SPACE] [ENTER]` ==> `Select` and `Start`

_eg_ When you check for __Controls.A__ button, the keyboard __[K]__ button is automatically checked also.


#### CURSOR CONTROL

Sometimes you want to have a repeat delay on the input, meaning that if you keep pressing a direction. It will fire once, then wait for a bit, then will start firing at intervals. Just how the cursor would do when you are writing on the keyboard. You can use `timePress()` funtion for this.

### `timePress(button,TimeA,TimeB,Accel)`

- `button:Int`: the button ID you want to read
- `TimeA:Float` : The First delay
- `TimeB:Float` : Interval that the function will fire after the first delay has passed
- `Accel:Float` : Accelerate the intervals. Use small values!
