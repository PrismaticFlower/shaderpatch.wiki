# Contents
1. [Intro](#intro)
2. [Rendertypes List](#rendertypes-list)
   * [pbr](#pbr)

## Intro
The material system in Shader Patch is designed to be generic and usable with custom rendertypes supplied by mods. However most people probably just want a few select rendertypes and Shader Patch aims to supply these out of the box as it were. The current selection of supplied rendertypes are listed here. (If you know a totally awesome rendering technique you'd really like a rendertype to be supplied for, feel free to open an [Issue](https://github.com/SleepKiller/swbfii-shaderpatch/issues/new).)

## Rendertypes List
Okay so I lied a bit, Shader Patch doesn't actually have enough built in rendertypes to warrant a list yet. Instead have a direct description of the only rendertype it does have.

### pbr
This rendertype unsurprisingly implements Phsyically Based Rendering using a Metallic-Roughness model. In order for it to render correctly Shader Patch's Effects System must be active with HDR rendering enabled. It has three core variations, each describe below. This is not a guide to Phsyically Based Rendering, for that you'll have to look elsewhere I'm afraid.

| Rendertype  | Description |
| ----------- | ----------- |
| `pbr`  | Fairly typical PBR shader, takes `AlbedoMap`, `NormalMap`, `MetallicRoughnessMap` and `AOMap` as input.  |
| `pbr.basic`  | Same as above only skipping the `MetallicRoughnessMap`. |
| `pbr.emissive`  | Same as `pbr` only also using and taking an `EmissiveMap`.  |

#### Material Properties

| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| `BaseColor` | Base colour multiplier. | `vec3` | |
| `Metallicness` | Metallicness factor. | `scaler` | In the case of `pbr.basic` it is the only Metallicness value. |
| `Roughness` | Roughness factor. | `scaler` | In the case of `pbr.basic` it is the only Roughness value. |
| `AOStrength` | AO multiplier. | `scaler` | Value will be multiplied with AO map to lighten or darken shadowing. |
| `EmissivePower` | Emission power. | `scaler` | Value determining how much to increase or decrease the brightness of emissive textures. `0.0` is no change. |

#### Texture Properties

| Texture | Description | `pbr` | `pbr.basic` | `pbr.emissive` |
| ------- | ----------- | ----- | ----------- | -------------- |
| `AlbedoMap` | Specifies the base colour map. If the material is transparent then this texture should use premultiplied alpha. | yes | yes | yes |
| `NormalMap` | Specifies the tangent space normal map. | yes | yes | yes |
| `MetallicRoughnessMap` | Specifies the metallic-roughness map. Metallic Map in red channels and Roughness Map in green channel. | yes | no | yes |
| `AOMap` | Specifies the ambient occlusion map. | yes | yes | yes |
| `LightMap` | Specifies the light map. | no | no | no |
| `EmissiveMap` | Specifies the emissive map. | no | no | yes |
