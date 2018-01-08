## FlxAutoText

Simple Autotype effect manipulating an `FlxText` to achieve the effect of slowly building up/typing.

### Features
- Supports carrier symbol/sprite
- Customizable **CPS** (characters per second)
- Markup tags inside the text can alter the behavior ( *add pauses, alter CPS, etc)*
- Pre-bakes line breaks, so that long words don't jump on the next line while filling.

### TAGS

`FlxAutotext` supports inline **tags**. Tags are read and processed as the engine reads the text from the source string. **ALL TAGS** go inside parenthesis in the source string like `"Hello (c3) world"` . The first part of the tag is the **functionality** and the second part **interger** is a parameter for that functionality. e.g. `(c3)` Is `change speed` to `3`

**List of Tags **
- `(Cn)` : Change the current **CPS**. `n` = the new CPS value, 0 for instant flow.
- `(wn)` : **Wait** for a set length of time. `n` = 1...9 Table Index of time to wait
- `(w0)` : **Pause** the flow and wait a `resume()` call
- `(mn)` : **WordWait** mode. Words fill normally at `n` speed and waits at " " and "-"
- `(p0),(p1)` : Force **New Page**, `p0` = Immediate, `p1` = also wait 
- `(s0),(s1)` : Force **Carrier state**, `s0` = Disable, `s1` = Enable
- `(f=____)`: Trigger a callback, will call `onEvent("@____")` where `____` is a custom string. *e.g. `(f=hello)` will trigger `onEvent("@hello")`


## FUNCTIONS

>TODO

## VARIABLES


### `sound:Dynamic`

You can set sound IDs in this object and have them play automatically at events.
**NOTE**, sounds will play with the `SND.play(_)` function

- `char:String` : Play this sound at a character being typed
- `wait:String` : Play this sound on a wait event
- `pause:String`: Play this sound on a pause

### `WAIT_TABLE`

An array of 10 slots `[0.1, 0.3, 0.5, 0.7, 1, 1.5, 2, 3, 4, 5]`. All wait calls will reference this array. If any wait tag is above index `9` it will mathematically wait `n/4` time.

You can **set** this table


### `MIN_TICK`

Minimum text update frequency. In order to be easier on the CPU, `FlxAutotext` doesn't update each and every frame, rather, at most it will update at this interval. In most cases it looks OK, but you can change it if you want and set it lower to suit your needs.
