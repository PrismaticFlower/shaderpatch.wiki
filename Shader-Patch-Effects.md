Shader Patch exposes additional rendering effects to mods that ask for them. The system for it is very similar to how materials work. In order to use SP effects your world needs to already have a normal world effects file setup, assuming you have that you just need to create a `*.spfx` file and name it the same name (excluding extension) as your normal world `.fx` file. You can do this by using **Effects Control** on the Developer Screen. Once you've done that when you munge your world the Shader Patch copy of it will contain a special chunk that'll trigger activation of SP effects.

After effects are enabled there are some important things that happen. The first is that rendering for the game world will start to be done using FP16 textures. The games owns HDR rendering will be turned off and all world rendering will be done in linear space. They are however necessary to permit accurate PBR and future extensions Shader Patch will provide.

## Current Effects
- [Colour Grading & Tonemapping](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Colour-Grading-&-Tonemapping-Effect)
- [Bloom](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Bloom-Effect)