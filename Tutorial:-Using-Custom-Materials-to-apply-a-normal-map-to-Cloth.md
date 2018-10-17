## Intro
This tutorial assumes you have already followed the [integration instructions](https://github.com/SleepKiller/shaderpatch/wiki/Integrating-Tools) for Shader Patch's tools. And also that you have preexisting modding knowledge, if you don't know how to create a custom side for a map go and learn how to do that first.

So I thought about what would be a neat example of how Shader Patch's materials can let you do things you can't normally do is to use them apply a normal map and specular lighting to cloth. So that's exactly what we're going to. I'm going to use `rep_inf_clonecommander.msh` and it's cloth but you can use any model that has cloth on it.

We'll be using this texture later on in the tutorial so if you're wanting to follow it word for word download this. Also make a custom `rep` side ready to munge, as that is what we'll be editing.

![repinfclonecommander.png](http://u.cubeupload.com/SleepKiller/repinfclonecommander.png)

## How Shader Patch's materials work
So first I want to quickly explain some terminology.

### Game Texture
This is any normal texture that the game has and uses to draw things. This is what any texture you've normally been using will end up as. Shader Patch can see these textures but has no knowledge of their name.  

### Shader Patch Texture
Or just "Patch Texture" for shorthand. This a texture that the game can not see but Shader Patch can and unlike Game Textures Shader Patch knows the name of Patch Textures.

### Rendertype
A named set of related shaders that are used to render objects on screen. Shader Patch Comes with several [rendertypes](https://github.com/SleepKiller/shaderpatch/wiki/Shader-Patch-Supplied-Rendertypes) for use by materials.

### Custom Material
A user supplied configuration that selects the Rendertype to use when drawing something,configures it and defines what Patch Textures to use as well.

___

Now that's a very basic high level overview of those concepts but it should be all you need to have fun playing around with Shader Patch's materials.

But we must sadly drop that nice high level abstraction of how things work for a bit. So Shader Patch's Custom Materials are actually built completely on top of Game Textures. 

When Shader Patch's tools munge a material file it's actually just turning it into a special Game Texture. And when it sees the game go to use this Game Texture it steps in and setups everything needed to draw the user's Custom Material. The inverse also applies when it sees that the special Game Texture is no longer being used to draw objects, it restores the normal render state of the game.

What this means is that Custom Materials are applied using the names of Game Textures. This may not make much sense now but it will later.

## Structuring our Stuff
Now when dealing with Custom Materials the number of files making up our side or world can grow by a lot. So before we do anything else we're going to help ourselves out and 
adjust the folder structure for our side a little bit. I found the making the following directories and using the accompanying pattern helpful in the past.

- `textures/` - Patch Textures used by Custom Materials go in here. Game Textures may also go in here provided the same image file is used by a Patch Textures.
- `materials/` - All Custom Materials go in here.
- `stock_textures/` - In cases where we have to modify the Patch Texture such that it is no longer usable as the original Game Texture (for the non-Shader Patch copy of the side/map) we place the original Game Texture in here.

## Setting up our Textures
Onto to the fun part now. First let's move `rep_inf_clonecommander_cape.tga` (and it's `.option` file) from `msh/` to `textures/`. Next each texture we want to expose to Shader Patch, thus turning it into a Patch Texture, needs a `.tex` file. `.tex` files are similar in a way to `.option` files in that they control how a texture will be munged (it's format, type, etc) they are also not optional.

So let's start by making a new file in `textures/` called `rep_inf_clonecommander_cape.tga.tex`. Then we want to copy this into it.

```yml
Type: "basic"

sRGB: no
PremultiplyAlpha: no
CompressionFormat: "BC1"

# Settings that are needed in v0.9.* but will be removed in v0.10.*.
WrapMode: "repeat"
Filter: "anioscoptic"
```

You can learn more about texture definitions over [here](https://github.com/SleepKiller/shaderpatch/wiki/Shader-Patch-Textures) but there are two important things we're doing here. 

First because this is a diffuse texture and we're **not** going to use it with Shader Patch's HDR rendering we set `sRGB` to no so that we get "correct" sampling. If we were going to use it with HDR rendering (once again because it is a diffuse texture) we would set it to yes.

Then because we don't have an alpha channel we set `PremultiplyAlpha` to false and we set `CompressionFormat` to "BC1". Patch Textures recieve better compression than Game Textures and have access to more compression formats, see the [documentation](https://github.com/SleepKiller/shaderpatch/wiki/Shader-Patch-Textures#compressionformat) for a complete listing.

Now remember the normal map from the top of the post? Download it, put it in `textures/` and make sure it is called `rep_inf_clonecommander_cape_normalmap.png`. Then once again make a new file in `textures/` named `rep_inf_clonecommander_cape_normalmap.png.tex` and put the following in it.

```yml
Type: "basic"

sRGB: no
PremultiplyAlpha: no
CompressionFormat: "BC3"

# Settings that are needed in v0.9.* but will be removed in v0.10.*.
WrapMode: "repeat"
Filter: "anioscoptic"
```

Again there are some things I want to draw attention to here. First `sRGB` is once again set to no because normal maps are **never** sRGB encoded. Next `PremultiplyAlpha` is set to no because although our normal map has an alpha channel it contains the specular gloss map and premultiplying that would be an error. (And premultiplying alpha with a normal map would be a significant error in any event.) The `CompressionFormat` we've chosen is "BC3" as it let's us have a high quality alpha channel in our image. If this normal map didn't have a gloss map we would likely want to choose "ATI2" as our `CompressionFormat` as it would let us get a bit more quality out of our compression at no increase in storage costs over "BC3".

And we're done setting up our textures. Hopefully that was fairly easy to understand and follow.

## Defining our Material
One last step before we can get to testing our material. In `materials/` make a file called `rep_inf_clonecommander_cape.mtrl` and fill it with this.

```yml
RenderType: "normal_ext.specular" 

Material:
   DiffuseColor:  [1.0, 1.0, 1.0]
   SpecularColor: [1.0, 1.0, 1.0]
   
   SpecularExponent: 32.0
   GlossMapWeight: 1.0

Flags:
   Transparent: no
   HardEdged: no
   DoubleSided: no
   StaticallyLit: no   
   Unlit: no
   
Textures:
   DiffuseMap: "rep_inf_clonecommander_cape"   
   NormalMap: "rep_inf_clonecommander_cape_normalmap"
   
   # If we were using a normal_ext.*.detail RenderType we would also have
   # DetailMap: "some_detail_texture"
   # DetailNormalMap: "some_detail_normal_map"
```

There are a few things to break down here. First we set the `RenderType`, we're going to be using the [normal_ext](https://github.com/SleepKiller/shaderpatch/wiki/normal_ext-Rendertype) family of rendertypes. Specifically `normal_ext.specular` which gives us the normal map and specular lighting we're after. If you want examples on the [pbr](https://github.com/SleepKiller/shaderpatch/wiki/pbr-Rendertype) family of rendertypes check out the [Materials & Effects Reference Map](https://github.com/SleepKiller/shaderpatch/wiki/Materials-&-Effects-Reference-Map).

Next we define the `Material` properties, most of these should be self explanatory. And you can check out descriptions of them over [here](https://github.com/SleepKiller/shaderpatch/wiki/normal_ext-Rendertype#material-properties).

The `Flags` are interesting. These aren't actually passed to Shader Patch and instead control some of the game's normal material flags. Shader Patch's material munger will edit these flags into any model's material info when it does it's fixs ups for the custom material. As such since cloth does not use the game's normal material flags these flags are actually useless for us, but for normal models they would not be and would do what they say. You can find descriptions of them over [here](https://github.com/SleepKiller/shaderpatch/wiki/Shader-Patch-Materials#flags). 

`Textures` should also be self explanatory we reference the textures the `RenderType` needs. As we learn from [here](https://github.com/SleepKiller/shaderpatch/wiki/normal_ext-Rendertype#texture-properties) we need to specify `DiffuseMap` and `NormalMap` so that is exactly what we do. Note that we leave both the image file extension out and the `.tex` file extension out.

## Lua Changes
Finally before we test we just need to edit our map's Lua script to load the Shader Patch version of the lvl when Shader Patch is installed and load the normal lvl when it isn't.

So say in the case of our example we had the following line in our map's script to load
up our custom clone commander.
```lua
ReadDataFile("dc:SIDE\\rep.lvl;rep_inf_ep3_officer")
```

We would want to change it to this.
```lua
-- First we test to se if Shader Patch is installed.
if (ScriptCB_IsFileExist("..\\shaderpatch\\installed") == 1) then
   -- If it is we load the Shader Patch version of our side.
   -- Note the addition of 'SP\\'.
   ReadDataFile("dc:SIDE\\SP\\rep.lvl;rep_inf_ep3_officer")
else 
   -- Otherwise we load the normal version of our side.
   ReadDataFile("dc:SIDE\\rep.lvl;rep_inf_ep3_officer")
end
```

That code should be simple enough to understand. In a large mod project you may want to
invest some time to create some abstractions around it but that is an exercise for the
reader. This should suffice to hit the ground running with Shader Patch's Custom Materials. 

## Testing Our Material

Finally we get to do the exciting thing and test the material! In our case I would say it's fine demonstration of Custom Materials, it may not convince you to run out and apply specular to the clone commander in your mod but it gets the point across.

![Shiny Shiny](http://u.cubeupload.com/SleepKiller/689StarWarsBattlefrontI.png)

[Source Files from the Tutorial](https://www.dropbox.com/s/shozrhmm89u87rw/rep.7z?dl=0)