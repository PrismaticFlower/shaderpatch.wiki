# Contents
* [Intro](#intro)
* [Getting Started](#getting-started)
  * [Saving Config for Direct Use](#saving-config-for-direct-use)
    * [Direct Use and Per World Configs](#direct-use-and-per-world-configs)
* [Individual Effect Documentation](#individual-effect-documentation)
  * [Control](#control)
    * [Control.HDR Rendering](controlhdr-rendering)

## Intro
Shader Patch's so dubbed "Effects System" is a way modders can apply configurable rendering effects to their maps when Shader Patch is installed. It is designed to be easy to use, customizable and performant. 

My hope is that modders will use it to fine tune the art of their mods in ways that the vanilla game is incapable of. Emphasis must also be placed on the fact that a mod using the Effects System will continue to work just fine on copies of the game that do not have Shader Patch installed. (Save the effects provided by SP obviously.)

## Getting Started
To get started we'll dive straight into the fun part. Fire up SWBFII and launch the map you want to apply the Effects System over. Once ingame you'll need to open SP's [Devloper Screen](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Developer-Screen), the default key to do this is **\\**.

The first thing you're interested in is the window named **Effects**. This window has all the modder controls for the effects system. It's important to note that any changes made under the **Control** tab require the Direct3D device to be reset, which can be done by pressing **Reset Device & Apply** under the **User Config** window.

To enable the Effects System simply check the **Enable Effects** box and reset the device. After you've done that you can start fiddling around with the controls under the other tabs. Any changes made under the other tabs do not require the device to be reset and will adjust immediately; it is very much intended to be a seamless What You See Is What You Get experience.

### Saving Config for Direct Use 
Integrating SP's mungers to your toolchain and outputting a separate `.lvl` to just use the Effects System is likely overkill and something most people don't need to do. To just use the Effects System by itself all we need to is save out the munged config and load it up explicitly from our Lua script.

Saving the needed config is easy, it can just be done from the **Effects** window. At the bottom of the **Control** tab are buttons for Saving and Opening configs. There are two ones for save **Save Config** and **Save Munged Config**. In this case click on **Save Munged Config**, navigate to where you want the config saved and hit Save. (Due to a strange bug you may have some difficulty changing the name of the saved file, in this case simply rename the file after you've saved it.) 

Be aware that SP can not load munged config's from the Devloper Screen, as such if you want to reload it from the Devloper Screen also save a copy of the config that isn't munged.

Now all that is left to is load the `.mspfx` file from your Lua scripts. The simplest way to do this to start with is to assume we're using one config for the entire mod and copy the `.mspfx` into the same folder as the mod's `core.lvl`. 

Then at some point in your Lua code, likely just after you've loaded the world's `.lvl`, you'll put the following snippet.
```lua
-- First check if SP is active.
if (ScriptCB_IsFileExist("..\\shaderpatch\\installed") == 1) then
   -- In this example we'll have put mod_config.mspfx in the same folder as core.lvl
   ReadDataFile("dc:mod_config.mspfx")
end
```

And we'll be all done. Aside from the fact that manually copying the config may be a bit laborious and we may want to have different configs for each world. In which case read [Direct Use and Per World Configs](#direct-use-and-per-world-configs) next. Else you're done!

#### Direct Use and Per World Configs
Having just one effects config is useful and easy but it lacks flexibility. If on one world you want to increase the brightness but on another you want to to decrease you'll quick start to get frustrated. Thankfully using a different config for each world isn't too much work and still doesn't require us to integrate SP's mungers. So firstly we'll need to put this line

The system we're going to create for doing this is going to involve us putting the munged effects config into our worlds `munged` folder. (This is not 
the folder used during the munge process, this is one that goes alongside `msh`, `odf`, `effects`, `world1`, etc, if you don't have one for your world the create it!)
From there we'll setup the munge scripts to automatically copy our `*.mspfx` files to be alongside our world `.lvl`.

Since the munge process pulls in everything from the `munged` when performing a munge all we need to do is add this line to our munge_world.bat script.
```bat
xcopy %MUNGE_DIR%\*.mspfx %OUTPUT_DIR% /D /Q /Y
```

Don't worry if you don't understand that line or have never edited your munge scripts before, because over [here](https://gist.github.com/SleepKiller/4109bae137379d211e5ae707324d8b55)
you can find a munge_world.bat with the changes already applied. Just copy that over `_BUILD/Worlds/munge_world.bat` and you'll be good to go!

Now after we've done that and save `configname.mspfx` config in the aforementioned `munged` folder of our map, all we then need to do is update our Lua script to this.
```lua
if (ScriptCB_IsFileExist("..\\shaderpatch\\installed") == 1) then
   ReadDataFile("dc:mapID\\configname.mspfx") 
end
```

Now you never need to worry about copying around the Effects config and you have the ability to use a unique config with each of your maps.

### Saving Config for use with Custom Materials
TODO: Write documentation here.

## Individual Effect Documentation

### Control Config
This one isn't actually an effect, rather it is the grouping used for settings that alter how the entire Effects System works.
#### Control.HDR Rendering