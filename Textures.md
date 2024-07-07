## About RE Engine textures:

Similar to most modern game engines, RE Engine uses PBR textures. Shaders and materials are usually setup to use channel packed textures.
This means that different types of textures can be stored on the Red, Green, Blue and Alpha channels. 

The texture names reflect this i.e.: `ALBM` stands for `AlbedoMetallic` where the albedo texture is using the Red, Green and Blue channels and the metallic map is stored on the Alpha channel.

You can find 2 different set of textures for most models, the ones next to the `.mesh` are the low-resolution textures usually not larger than 1024x1024. The high-resolution textures can be found in the `streaming` folder.
> Low-Res: 
\
`re_chunk_000\natives\STM\_Chainsaw\Character\wp\wp40\wp4000\00\wp4000_00_laser_albd.tex.143221013`

> Hi-Res: 
\
`re_chunk_000\natives\STM\Streaming\_Chainsaw\Character\wp\wp40\wp4000\00\wp4000_00_laser_albd.tex.143221013`

Replacing the low-resolution texture with the high-resoultion texture will force the game to always load the hi-res file.
This can make packing mods simpler because you don't have to include the streaming folder in your mods. However, forcing the streaming textures can impact performance, so it is **recommended** that you include high- and low-resolution textures in your mods.

## Viewing and exporting textures with Noesis:

After [extracting the game files](https://github.com/Modding-Haven/REEngine-Modding-Documentation/wiki/Extracting-Game-Files) you can preview, export and convert `.tex` using Noesis.
\
To do so follow these steps:

* Download and extract [Noesis](https://www.richwhitehouse.com/index.php?content=inc_projects.php&showproject=91)
  * Rename Noesis.exe to Noesis32.exe and the Noesis64.exe to Noesis.exe
* Download and extract [RE-MESH-Noesis-Plugin](https://github.com/alphazolam/fmt_RE_MESH-Noesis-Plugin)
  * Copy the `fmt_RE_MESH.py` file to your `[Noesis Installation Path]/plugins/python]` folder.

* Opening a `.tex` file with Noesis will automatically load it, once the plugin is installed.

> [!tip]
> To change the Alpha channel's blend mode, click on the highlighted icon on the texture preview tab:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Noesis-Tex/ree-noesis-tex-01.png" height = 120>

***
* You can export textures by right-clicking on the texture and selecting `Export` or alternatively `File > Export`
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Noesis-Tex/ree-noesis-tex-02.png" height = 500>

* In the 'Export Media' popup window you can choose the format you want under the 'Main output type' dropdown menu.
\
TGA or DDS are the recommended formats, because most other formats won't preserve the Alpha Channel correctly.
 <img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Noesis-Tex/ree-noesis-tex-03.png">

## Texture Types:
Here you can find a list of what each abbreviation stands for. Textures are going to be in channel order from left to right: Red, Green, Blue and Alpha.
If only 2 textures are shown assume that the first texture takes up the Red, Green and Blue channels and the second texture goes on the Alpha channel unless stated otherwise.

### ALBD - AlbedoDielectric
> Albedo is sometimes called Base Color. The Dielectric texture is an inverted Metallic map, where black is metallic.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-albd.png">

***
### ALBM - AlbedoMetallic
> Albedo is sometimes called Base Color. Metallic or Metalness is a black and white mask texture where white is metallic.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-albm.png">

***


### ATOC - AlphaTranslucentOcclusionCavity
> Four mask textures where the Alpha channel stores a Cavity map.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-atoc.png">

***

### ATOD - AlphaTranslucentOcclusionDirtmask
> Same as ATOS/ATOC but the Alpha channel is used to store a dirt mask.
\
> *In the example below the Red and Green channels are unused.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-atod.png">

***

### ATOS - AlphaTranslucentOcclusionSubSurfaceScattering
> ATOS is made up of 4 black and white mask textures, where the Alpha channel stores an SSS map.
\
> Often only the Blue channel is used for Ambient Occlusion.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-atos.png">

***

### LYMO - LayerMaskOcclusion
> Three different mask textures and an AO map for the Alpha, most commonly used for environment assets.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-lymo.png">

***

### NRMR - NormalRoughness
> The normal map's format is DirectX. Which means that the Red channel corresponds to the X component of the surface normal vector and the Green channel to the Y component. The Blue channel would hold the Z component of the surface vector but since we are in 2D that is omitted and because of that it should be left as white.
\
> R = Normal X
\
> G = Normal Y
\
> B = N/A
\
> A = Roughness
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrmr.png">

***

### NRRC - NormalRoughnessCavity
> Mostly found in newer RE Engine titles and the first type of texture that doesn't follow the channel naming scheme.
\
> R = Roughness
\
> G = Normal Y
\
> B = Cavity
\
> A = Normal X
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrrc.png">

***

### NRRT - NormalRoughnessTranslucent 
> Same as NRRC but instead of a cavity map on the Blue channel it stores a translucency mask texture.
\
> R = Roughness
\
> G = Normal Y
\
> B = Translucency
\
> A = Normal X
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrrt.png">

***

### MSK - Mask
> Black and white mask textures, you can find different variants like `MSK2` and `MSK4` but they are essentially the same.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-msk.png">

***

### VECM - VectorMask
> One of the rarest texture types in RE Engine games, where the RGB channels are used to store vector directions and the Alpha channel is used as mask.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-vecm.png">

***
<kbd> <br> [Back to Top](#about-re-engine-textures) <br> </kbd>
<kbd> <br> [Return to Home Page](https://github.com/Modding-Haven/REEngine-Modding-Documentation/wiki) <br> </kbd>