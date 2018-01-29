## Flixel System Global Settings 

Static class helper for **General System Parameters**, you can access this from anywhere in your codebase. Handles some library specific components and some system global functionalities like Antialiazing and on state switch function overrides.

### What is autoloaded from the global parameters `params.json` file :

The node `sys` **MUST EXIST** in the global parameters file, the fields are read and copied to the FLS object. 

>**NOTE** : Even though the node `sys` is mandatory the fields inside it are **optional** and you can set whichever you choose
    
- **NAME** : Game/program specific name
- **VERSION** : String version ID
- **ANTIALIASING** : Bool, Starting state of camera filtering
- **FULLSCREEN** : Bool, Staring state of fullscreen
- **VOLUME** : Float, Starting global volume
- **FPS** : INT, Set the program Frames Per Second
- **VOL_SOUND** : Float, Volume multiplier for all the sounds
- **VOL_MUSIC** : Float, Volume, multiplier for all the music
- **WEBSITE** : String, game website in case you want to access it from the code



### EXTENDED CLASS

You can choose to override the FLS function by setting an extended class so that you can get callbacks on these:

- Program One Time Initialization
- OnStateSwitch
- OnGameReset

You can set the extended class in the program's `MAIN` function right on the `init()` function.


--TODO, MORE DOCS--

