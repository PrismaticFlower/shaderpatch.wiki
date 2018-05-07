## Getting Started with Custom Materials
Shader Patch's material system has been designed to hopefully be simple and easy to use. This guide should give you all the information you need to hit the ground running with it.

### How It Works
Shader Patch doesn't actually do any edits to the games code, it uses metadata from shaders to work out when to do things and what is happening. The materials system is much the same. Shader Patch includes tools that will munge a material into a special texture, this texture isn't a texture at all and is instead all the information Shader Patch needs to override shaders.

When the game tells Direct3D to bind the texture SP recognizes this and intercepts it, changing the render state to that what the material wants. Then when the game unbinds the texture it puts everything back to normal.

Now this leads to a very important piece of information. Materials are applied by having a name matching that of a texture a model references. 

So if we have a model section with a diffuse texture "amazing_bricks" and we wanted to apply a custom material to this model section we would name our material also "amazing_bricks". Make sense? If not at the end there are some example files you can download.

### Install Shader Patch
You won't get very far without it,  grab the newest version from [here](https://github.com/SleepKiller/swbfii-shaderpatch/releases).

### Install & Integrate Tools
First things first, install the tools check out [this](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Integrating-Tools) guide for how to do that and then come back!

### Handle Shader Patch Loading
If you followed the integration instructions correctly you should now be getting two `.lvl` files output for your world/side, one for you to load when Shader Patch isn't present (or custom materials are disabled by the user) and one for you to load when Shader Patch is present.

When Shader Patch is installed and the custom materials are enabled it creates the empty file `data\shaderpatch\materials_enabled`. That means picking which `.lvl` to load is as simple as replacing your normal `ReadDataFile` call with this.

```lua
if (ScriptCB_IsFileExist("..\\shaderpatch\\materials_enabled") == 1) then
   -- Note the addition of 'SP\\'.
   ReadDataFile("dc:MOD\\SP\\MOD.lvl", "PBR_conquest")
else
   ReadDataFile("dc:MOD\\MOD.lvl", "PBR_conquest")
end
```

Your mod will now work regardless of if Shader Patch is installed, if it isn't it'll just fallback to the normal game `.lvl`.

### Learn About All The Shader Patch Things
There are three key things you need to learn before you're all set. Links to their documentation are below, in general you should be able to skim read them and just reference back to them when you have questions.

* [Materials](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Shader-Patch-Materials)
* [Textures](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Shader-Patch-Textures)
* [Supplied Rendertypes](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Shader-Patch-Supplied-Rendertypes)
* [Effects](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Shader-Patch-Effects)
* [Developer Screen](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Developer-Screen)

Also [here](https://drive.google.com/open?id=1vKV6zo-s-eojiks7H-6L1_X37qg9kWtf) are some example `.mtrl` and `.tex` files. The accompanying `.png` files to the `.tex` files are not included because I do not have any PBR test files I can legally redistribute.

Have fun, feel free to ask questions and maybe if Shader Patch proves useful to you contribute to it. Improvements to this documentation would be greatly appreciated!