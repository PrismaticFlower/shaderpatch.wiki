It is perfectly possible to use the effects system and add a snazzy look to your map without touching SP's mungers at all. This rough guide should get you on your way, if you hit any problems (or have any feedback or request!) don't hesitate to ask for help! First you need to get into the [Developer Screen](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Developer-Screen). 

Once you've done that you need to Check the `Enable Effects` box under `Effects Control`, and depending on if you want to use HDR rendering or not the `HDR Rendering` box. After that at the bottom `User Config` there is a button `Reset Device`, clicking this will reset the game's rendering device and activate the effects system. Whenever you make a change to `Enable Effects` or `HDR Rendering` the device must be reset for the changes to apply correctly.

After that you can start tweaking the parameters to your heart's content, once you have the config you want for a map you'll want to click `Save Munged Config` under `Effects Control`. Pick a place to save the munged config. For this example I'll assume you left it with it's default name `mod_config.mspfx`.

Then open up the map script and at some point in it, let's say right after we've loaded up the world `.lvl` we need to put this. 
```lua
-- First check if SP is active.
if (ScriptCB_IsFileExist("..\\shaderpatch\\installed") == 1) then
   -- In this example we'll have put mod_config.mspfx in the same folder as the world .lvl
   ReadDataFile("dc:MOD\\mod_config.mspfx")

  -- Or you can do this to irritate people.
  -- ReadDataFile "dc:MOD\\mod_config.mspfx"
end
```

And we're done! Aside from the fact you'll need to copy over `mod_config.mspfx` (or whatever you called it!) to where we're saying it is in the script of course.