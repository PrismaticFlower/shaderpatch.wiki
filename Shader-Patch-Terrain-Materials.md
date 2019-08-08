# Contents
* [Intro](#intro)
* [Low Detail Handling](#low-detail-handling)
* [Triangle Texture Selection](#triangle-texture-selection)

## Intro
As of v1.1 terrain can also now have SP materials applied to it but because terrain isn't drawn in the same way as regular models the process for doing so is different.

First instead of having `.mtrl` files each terrain has a single `.tmtrl` file. Next terrain materials can not share textures with other materials. (They can both use but the terrain will get it's own copy, more on this later.)

When `material_munge` encounters `MAP.tmtrl` file it first loads `MAP.ter` from the same folder and also loads `MAP.terrain` (the munged version `MAP.ter`) from `_BUILD\Worlds\SPT\PC`.

It will then generate new geometry for the terrain from `MAP.ter`. The old terrain geometry from the loaded `MAP.terrain` is discarded. (Note that this happens in memory, the original `MAP.terrain` on disk is never modified.)

Then the terrain geometry's triangles are sorted into segments on an 8x8 grid. These segments are then sorted into models, one for every 48 segments. Using a defined max of 6 models, but obviously currently only 2 are used. These models are appended to SP's copy of `MAP.terrain`.

Finally in order to make the new terrain models show up a world layer is also created and appended to `MAP.terrain`. This layer will define an object that references each of the terrain's models. Again up to a limit of 6. Each object will be unnamed and will use `com_inv_col_8` as it's class. (However despite using an object class explicitly for the purposes of providing collision none of the terrain objects have collision, the terrain collision comes from the original collision in `MAP.terrain`.)

Once all that is done `MAP.terrain` is saved into `_BUILD\Worlds\SPT\PC_SP` for SP's `lvl_pack` to pickup and use instead of the game's regular terrain.

Next the textures for the terrain will be assembled and packed together. The textures referenced in `MAP.tmtrl` must have `.*.tex` files so that they produce `.sptex` files in `_BUILD\Worlds\SPT\PC_SP` for this step. If they are only used by the terrain then setting `Uncompressed` and the seldom documented `NoMips` both to `yes` in the texture's `.tex` file can save you some time when munging.

Each of the textures will be loaded and assembled arrays with the other textures. This let's the textures being used by the terrain be controlled at a primitive level instead of segment level and reduces GPU state changes while drawing. However it has the downside that all the textures must have the same resolution.

If the texture resolutions do not match (or they are not a power of two) then the size of the largest one will be taken, rounded to the next largest power of two in each direction (1000x400 becomes 1024x512) and all the textures will be resized to that resolution automatically.

Texture types are also packed together to reduce memory requirements. (AO is placed in the alpha channel of the diffuse texture for instance.) But the exact details of this are larger unimportant. But below is high level list of the resulting arrays.

1. Color Maps + AO
2. Normal Maps + Gloss (or MetallicRoughness)
3. Height Maps

Because I'm a ~~lazy~~ busy person I haven't had time to refactor out the texture processing in `sp_texture_munge` and make it usable in `material_munge` so instead of the usual texture compressor DirectXTex's GPU compressor is used. This will likely cause your GPU usage go up to close to 100%, there is nothing wrong with this obviously (unless something is **really** wrong with your PC) but I figured I'd leave a note about it so no one gets confused/surprised.

After that the textures are saved. And then as a last step the material files to tie it all together are created for the terrain's models.

## Low Detail Handling
A low detail model for the far scene is also created for the terrain in addition to the normal ones. This is created by downsampling the terrain to 64x64 grids (or 65x65 points). This downsampled terrain then goes through most of the same processes as the regular terrain except it isn't sorted into segments. It is instead kept as a single model so that it can be drawn in a single draw call. 

In theory this should have the least CPU impact on the game at the cost of some GPU overdraw in the far scene. It remains to be seen if this is a worthwhile trade off.

Additionally the low detail terrain will use a separate (automatically generated) material that will have any parallax effects disabled for it and won't use height map based blending.

## Triangle Texture Selection
Each triangle on the terrain can only blend between up to three textures at once. The way this is done is intended to be intuitive and just give the right result. So in most cases you shouldn't have to worry about it. 

But for those pesky times when you're seeing hard edges with your texture blending it probably pays to know how textures are selected. 

First the texture weights of the three terrain points making up the terrain are fetched and then all the weights of all their neighboring points are fetched. The badly made illustration below shows this process for a hyopthetical triangle. Each black point is a point on the terrain being whose texture weights are being fetched. 

[[/images/terrain_texture_selection.png|Points considered during selecting textures for a triangle.]]

The textures to use are then selected by working down the texture weights from the top. The first texture to have non-zero weight across all the fetched points is selected as the first texture. Then the process repeats starting from the selected texture, the first texture to have non-zero weight across the points below it is chosen. Repeat one last time for the final texture.

If we reduce the explanation down to one point and we had these weights in ZE for that point the textures in bold would be the ones chosen to be used

- 16 - 0
- **15 - 10**
- 14 - 0
- 13 - 0
- 12 - 0
- 11 - 0
- **10 - 128**
- **9 - 64**
- 8 - 32
- 7 - 0
- 6 - 0
- 5 - 20
- 4 - 0
- 3 - 0
- 2 - 0
- 1 - 255
