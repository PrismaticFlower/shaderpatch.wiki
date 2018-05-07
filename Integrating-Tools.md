# Contents
1. [Intro](#intro)
2. [Install Tools](#install-tools)
2. [Integrate Tools](#integrate-tools)
   * [Integrating for Worlds](#integrating-for-worlds)
   * [Integrating for Sides](#integrating-for-sides)
   * [Manual Integration](#manual-integration)

## Intro
Shader Patch comes with a set of tools to support custom material creation. In order to use custom materials in your mod you must integrate these tools into your munge process. 

This guide will teach you how to do just that. The process should be incredibly simple, but the guide does assume that you've already installed Shader Patch and that you're familiar with (at least to a basic extent) the structure of the modtools.

## Install Tools
First you're going to go to your game's install directory. From here you're going to go into `data\shaderpatch\bin\`, once there select everything in the folder and hit copy. (Pedantically you can leave the VC++ redistributable behind, but who has time for that! There are materials to make!)

Next you're going to go to your modtools install directory, from there you'll go into `ToolsFL\bin\` and paste the copied files from `data\shaderpatch\bin\` into it. 

The tools are now installed and ready to be called from the munge scripts.

## Integrate Tools
Now that we've installed our tools we're practically ready to burst from excitement! But we just have a couple things left to do before we're ready to start going crazy with our custom materials.

You can integrate the tools with any `.lvl`'s build process but I'm only going to cover integrating with sides and worlds. But first we need to decide if we want to integrate on a per-mod basis or for all future mods we make. 

Go back to your modtools install directory and now depending on if you want to integrate for all future mods or for an existing mod you'll either go into `Data\_BUILD` or `DataMOD\_BUILD`. Now if you've never messed with the munge scripts before then don't panic, pre-edited ones are linked to below that you can copy-n-paste.

### Integrating for Worlds
To begin simply open up `Worlds\munge_world.bat` in your favourite text editor. Then go over [here](https://gist.github.com/SleepKiller/688ed49e361df1e7e6bf9687e92a6776), copy the complete contents of the gist and replace the contents of your `munge_world.bat` with it.

### Integrating for Sides
Almost the same as above, open up `Worlds\munge_side.bat`. Go over [here](https://gist.github.com/SleepKiller/bebcc8506eeced33f2ee52f29e63d154), copy and replace.

### Manual Integration 
But, but, but what if I have customized my munge world/side scripts? Not to fear, integration is actually only a couple of commands.

First identify the point where afterwhich all files are munged but `levelpack` has yet to be called. Right after that point insert the following commands. 

```batch
@REM Shader Patch Mungers
set MUNGE_DIR_SP=%MUNGE_DIR%_SP
set OUTPUT_DIR_SP=%OUTPUT_DIR%\SP

material_munge --sourcedir %SOURCE_DIR% --mungedsourcedir %MUNGE_DIR% --outputdir %MUNGE_DIR_SP% --descdir %MUNGE_BIN_DIR%\rendertype_descriptions 2>>%MUNGE_LOG%
sp_texture_munge --sourcedir %SOURCE_DIR% --outputdir %MUNGE_DIR_SP% 2>>%MUNGE_LOG%
```

Also if this is a world add the following commands after the above ones.
```batch
@REM Shader Patch Effects Handling
spfx_munge --sourcedir %SOURCE_DIR% --outputdir %MUNGE_DIR_SP% 2>>%MUNGE_LOG%
configmunge -inputfile *.tmpfx -sourcedir %MUNGE_DIR_SP% -outputdir %MUNGE_DIR_SP% -chunkid fx -ext game_envfx 2>>%MUNGE_LOG%
```

Then find the point at which `levelpack` is called to create the .lvl and add on one of these commands after it.
```batch
@REM For worlds.
lvl_pack --sourcedir %%a --outputdir %OUTPUT_DIR_SP% -i %MUNGE_DIR_SP% -i %MUNGE_DIR% -i %WORLDS_COMMON_MUNGE_DIR% -e %COMMON_MUNGE_DIR%\core.files -e %COMMON_MUNGE_DIR%\common.files -e %COMMON_MUNGE_DIR%\ingame.files 2>>%MUNGE_LOG%
```

```batch
@REM For sides.
lvl_pack --sourcedir %SOURCE_DIR% --outputdir %OUTPUT_DIR_SP% -i %MUNGE_DIR_SP% -i %MUNGE_DIR% -i %SIDES_COMMON_MUNGE_DIR% -e %COMMON_MUNGE_DIR%\core.files -e %COMMON_MUNGE_DIR%\common.files -e %COMMON_MUNGE_DIR%\ingame.files 2>>%MUNGE_LOG%
```
If you've customized your munge variables as well you'll need to update those to!

### End
Assuming you took one of the above integration steps you're now all setup to start munging custom materials!