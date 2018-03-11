#### When I load a map, everything in the world is black!

This is most likely being caused by Shader Patch not actually being loaded. Shader Patch has two main components, the `dinput8.dll` which handles hooking Direct3D and performing supporting actions. It also has a custom `core.lvl` containing new shaders for the game, these shaders are dependent on information supplied by the Direct3D hook. Without it they're unable to calculate lighting for the game correctly, resulting in the world being black.

There are currently two known causes for this, the first is that Shader Patch is not installed correctly. Go to your game install and verify that `dinput8.dll` is in the same folder as `battlefrontii.exe`. If it isn't you have a bad install and need to reinstall.

The second is that you have compatibility settings for Star Wars Battlefront II interfering with hooking Direct3D. Some compatibility settings override which `dinput8.dll` to load, when this happens Windows loads the compatibility one instead of Shader Patch's one. To fix this right click on `battlefrontii.exe`, go to properties and make sure no OS compatibility mode is set and no DPI scaling compatibility setting is set.

![](http://i.cubeupload.com/L6aemk.png)
