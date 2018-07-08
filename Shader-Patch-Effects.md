Shader Patch exposes additional rendering effects to mods that ask for them. The system for it is very similar to how materials work. In order to use SP effects your world needs to already have a normal world effects file setup, assuming you have that you just need to create a `*.spfx` file and name it the same name (excluding extension) as your normal world `.fx` file. You can do this by using **Effects Control** on the Developer Screen. Once you've done that when you munge your world the Shader Patch copy of it will contain a special chunk that'll trigger activation of SP effects.

## Current Effects
- [Colour Grading & Tonemapping](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Colour-Grading-&-Tonemapping-Effect)
- [Bloom](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Bloom-Effect)

## Control Parameters
#### HDRRendering
If set to true the game will be rendered out in linear colour space and will be done using float-point textures. This let's pixels achieve a brightness of over 1. Effects like Bloom can look better when done with HDR rendering, however it is more expensive (though likely not prohibitively so) and does produce visually different results to the game's regular rendering.
