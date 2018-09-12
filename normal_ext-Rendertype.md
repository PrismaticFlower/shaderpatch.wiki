A requested rendertype that I am all too keen to provide. The goal is to provide a single pass way of drawing normal mapped objects. (And the provide a simple way for models receive specular lighting for all lights affecting them rather than just those marked for it.)

All rendertypes with a `SpecularExponent` of `64.0` should aim to simply be faster replacements for the stock equivalent without any significant visual deviation. 

| Rendertype  | Description |
| ----------- | ----------- |
| `normal_ext`  | Normal mapped diffuse lighting.  |
| `normal_ext.detail`  | Normal mapped diffuse lighting with detail maps. |
| `normal_ext.specular`  | Normal mapped diffuse and specular lighting.  |
| `normal_ext.specular.detail`  | Normal mapped diffuse and specular lighting with detail maps.  |

### Material Properties
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| `DiffuseColor` | Material Diffuse Color | `vec3` | Set the diffuse color to be multiplied with the diffuse map. |
| `SpecularColor` | Material Specular Color | `vec3` | Set the specular color for the material. Has the same effect as the game's specular color parameter. |
| `SpecularExponent` | Roughness factor. | `scaler` | Set the specular exponent for the material. The game's default specular exponent is roughly `64.0, so when in doubt use that. |
| `GlossMapWeight` | Gloss Map Weight | `scaler` | Set the weight of the gloss map to a value between `0.0` and `1.0`. A value of `1.0` indicates to use the gloss map while a value of `0.0` indicates to not use the gloss map and have the specular be at full intensity across the surface. Any other value mixes between full intensity and the intensity specified by the gloss map. When in doubt set this to `1.0`. |

### Texture Properties

* `DiffuseMap` - Set the diffuse map, same as the game's normal diffuse texture. Should use `BC1` or `BC3` format. (See [here](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Shader-Patch-Textures#compressionformat).) The alpha channel is never the gloss map, instead it is (if transparency is enabled in the material flags) transparency If the texture is being used in a transparent material then `PremultiplyAlpha` should be `true`. If the material will be used with HDR rendering then `sRGB` should be `true`, otherwise it should be `false`.

* ` DetailMap` - Set the detail map to be blended with the diffuse map by doing `Diffuse * (Detail * 2)`. Format should be `BC1`.

* `NormalMap` - Set the normal map. Unlike `pc_TextureMunge` `sp_texture_munge` can not convert height maps to normal maps so the input must be a normal map already. If the material's rendertype is `normal_ext.specular` then the format for the texture should be set to `BC3` and the gloss map for the material should be in the alpha channel. If the material is diffuse only then the format should be  `ATI2`.

* `DetailNormalMap` - Set the detail map normal map to be blended with the diffuse map at runtime. Format should always be `ATI2`.
