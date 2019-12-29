## Common Problems & Solutions

- [I've installed Shader Patch and the game is windowed.](#ive-installed-shader-patch-and-the-game-is-windowed)
- [I want the main menu to be full-screen.](#i-want-the-main-menu-to-be-full-screen)
- [I want to change resolutions.](#i-want-to-change-resolutions)

#### I've installed Shader Patch and the game is windowed.
By default, once you're out of the main menu and loading a map Shader Patch is designed to automatically make the game full-screen.

If the game stays windowed even when loading a map then you're game's resolution is likely set to 800x600. Although SP overrides the game's resolution it won't do so by default for 800x600 in order to keep the mission select interface usable.

Go into your game's settings and change the selected resolution from 800x600 to 1024x768. SP will take care of the rest. If you only see 800x600 in the settings then quit the game, go into your GameData folder then into `data` -> `_lvl_pc` and delete `vidmode.ini`. This should force the game to regenerate it's resolution list next time you start it.

#### I want the main menu to be full-screen.
Simply open up the user config (the `shader patch.yml` in your game's directory) in your preferred text editor (notepad is fine if you don't have one) look for `Treat 800x600 As Interface` and set it to `no`. SP should now always make the game full-screen, even in the main menu.

#### I want to change resolutions.
Unfortunately SP does not currently support display mode changing. This is because SP never actually puts the game into exclusive full-screen, instead it just makes the game's resolution match your desktop resolution and position's the game's window accordingly. On Windows 10 this gives you all the performance gains (and in some cases more, like when you have something overlaid on top of the game) of exclusive full-screen without any of the pain or problems of exclusive full-screen.

And for most people that is exactly what they want and it works great. Combine that with the simple settings in the user config `Screen Percent` and `Treat 800x600 As Interface` that give you basic control of the game's resolution and implementing resolution changing just never felt worth it. After all there is only one developer working on SP and I have to pick and choose what I work on in order to get anything done.

If you do want proper support for display mode changing and/or custom resolutions then you should let me know. I often prioritize what I work on based on demand, so if there are a lot of people asking for it then it makes it more likely to happen.