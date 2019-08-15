A rendertype that let's you use easilly use skyboxes ingame. Should be applied to the sky dome model or equivalent. Can only be applied to `Unlit` models!

| Rendertype  | Description |
| ----------- | ----------- |
| `skybox`  | Simple skybox.  |
| `skybox.emissive` | Skybox with an emissive skybox overlaid on top. See [EmissivePower](#EmissivePower) and  |

### Material Properties

#### 

#### EmissivePower

Type: `float`

Value determining how much to increase or decrease the brightness of emissive textures. 0.0 is no change.


### Texture Properties

* `DiffuseMap` - Set the diffuse map, same as the game's normal diffuse texture. Should use `BC7` or `BC7_ALPHA` format. (See [here](https://github.com/SleepKiller/swbfii-shaderpatch/wiki/Shader-Patch-Textures#compressionformat).) The alpha channel is never the gloss map, instead it is (if transparency is enabled in the material flags) transparency If the texture is being used in a transparent material then `PremultiplyAlpha` should be `true`. If the material will be used with HDR rendering then `sRGB` should be `true`, otherwise it should be `false`.

* `Skybox` - Sets the skybox texture. Must be a cubemap. The format should either be set to `BC7` or `BC6H_UF16` for HDR skies. Or if you really need max quality and don't mind the performance cost you could also set `Uncompressed` to `yes`. If the skybox is going to be used with HDR rendering the `sRGB` value should be set to `yes`.

* `SkyboxEmissive` - Sets the skybox emissive texture. Must be a cubemap. The format should either be set to `BC7` or `BC6H_UF16`. If the skybox is going to be used with HDR rendering the `sRGB` value should be set to `yes`.
