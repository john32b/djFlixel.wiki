## SND

Static class helper for **Sound Functionalities**, you can access this from anywhere in your codebase.

### Features

- Custom sound metadata, ability to pre-declare volumes of sound assets
- Quickly group sounds together and play a random sound from a group (*useful in explosions, etc*)
- Automatic file type (**.ogg** | **.mp3**) of sound to play based on build target

### Sound Metadata

You can declare sound metadata in the global parameters file `params.json` under an array called `soundFiles`. The data is automatically loaded when the game boots.

**What is does**: 

Declaring sound metadata is **optional** and you can do it for just some of the sounds of the project. You can use it if you want to apply custom volumes to sound assets, Group many sounds together in a group and then play them at random. Use simple sound ID strings that you can change the actual file they point to later, so you don't have to make any changed to your code.


**Sound Metadata Node Definition**

- **`id`** : String, *[Optional], if ommited will be copied from file or asset*
    - You can give a short id for the sound, and you can later play it with `SND.play(id)
- **`file`** : String, *[NOT NEEDED if `asset` is set] *
    - The FILENAME/PATH of the sound **WITHOUT** the extension!!
    - e.g. If the normal asset path for a sound is `"assets/sounds/jump1.mp3"`, the `file` should be `"assets/sounds/jump1"`
- **`asset`**: String, *[NOT NEEDED if `file` is set]*
    - The actual assetname of the sound. Useful in some cases where you have declared sounds with custom asset IDs in `project.xml`
    - e.g. (in project.xml)
    ```xml
    <assets path="../assets/sounds" rename="sounds" embed="true">
	    <sound path="sound_324.mp3" id="newID" /> 
	</assets>
    ```
    - in the above case you should declare `asset=newID`

- **`vol`**: Float, *[Optional]*
    - Set the playing volume of that sound to a ratio of 0-1



### A MetaData Node example in `params.json` :

```json
"soundFiles" : 
[
    {"file":"fall_01", "group" : "fall" },
    {"file":"fall_02", "group" : "fall", "vol":0.5},
    {"id":"error",   "asset":"cerr",  "vol":0.7},
    {"file" : "boom" , "vol":0.2}

]
```

**In the above example**
- A **group** `fall` is created and two sounds are included to it. (`fall_01` and `fall_02`),sound `fall_02` will also play with a volume multiplier of (0.5)
- The sound with **ASSET ID** `cerr` will play with a volume multiplier of (0.7), and will be able to play with `SND.play('error')`
- The soundfile `boom.mp3` or `boom.ogg` will play with a volume multiplier of (0.2) and will be able to play with `SND.play('boom')`


## FUNCTIONS

### `playGroup( groupID )`

Once you have declared sound groups properly, you can play a random sound from a group with this function


### `play()`
todo

### `playFile()`
todo

### `playAsset()`
todo

### `playMusic()`
todo