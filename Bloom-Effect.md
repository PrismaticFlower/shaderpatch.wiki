## Description
The game of course comes with a stock bloom effect, however it can be blocky and have artifacts as (kind of) seen over [here](http://i.cubeupload.com/QZSmty.png).
Shader patch for maps that elect to use it, comes with a higher quality and more customizable bloom. Seen over 
[here](http://i.cubeupload.com/zWhcZb.png).

### Parameters
The parameters below are identified by their name in effects config, although it general it is likely best to use the debug screen configurator for the effect instead of manually tweaking the config.

#### Enable
Switch the bloom effect on or off.

#### Threshold
Controls the luminance threshold at which pixels will be bloomed. Lower will make more pixels be bloomed, higher will make less be bloomed.

#### Intensity
Sets the overall scale for the bloom effect.

#### Tint
Sets a colour to tint the bloom with.

#### STAGEScale & STAGETint
Each of these is the same as the global Intensity and Tint however it only effects it stage of the bloom effect. Due to the way these are applied you should avoid setting any to black or zero until you have fiddled with the controls and understand how they work in conjunction with each other.

Possible values for `STAGE` are.
* Inner
* InnerMid
* Mid
* OuterMid
* Outer