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

> [!note]
> If you're unfamiliar with PBR Textures these guides might help:
> - [The PBR Guide - Part 1](https://www.adobe.com/learn/substance-3d-designer/web/the-pbr-guide-part-1)
> - [The PBR Guide - Part 2](https://www.adobe.com/learn/substance-3d-designer/web/the-pbr-guide-part-2)

## Previewing and exporting textures with Noesis:

After [extracting the game files](https://github.com/Modding-Haven/REEngine-Modding-Documentation/wiki/Extracting-Game-Files) you can preview, export and convert `.tex` files using Noesis.
\
To do so follow these steps:

* Download and extract [Noesis](https://www.richwhitehouse.com/index.php?content=inc_projects.php&showproject=91)
  * Rename Noesis.exe to Noesis32.exe and the Noesis64.exe to Noesis.exe
* Download and extract [RE-MESH-Noesis-Plugin](https://github.com/alphazolam/fmt_RE_MESH-Noesis-Plugin)
  * Copy the `fmt_RE_MESH.py` file to your `[Noesis Installation Path]/plugins/python]` folder.

* Opening a `.tex` file with Noesis will automatically load it, once the plugin is installed.

> [!tip]
> To change the Alpha channel's blending mode, click on the highlighted icon in the texture preview tab:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Noesis-Tex/ree-noesis-tex-01.png" height = 120>

***

* You can export textures by right-clicking on the texture and selecting `Export` or alternatively `File > Export`
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Noesis-Tex/ree-noesis-tex-02.png" height = 500>

* In the 'Export Media' popup window you can choose the format you want under the 'Main output type' dropdown menu.
\
TGA or DDS are the recommended formats, because most other formats won't preserve the Alpha Channel correctly.
 <img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Noesis-Tex/ree-noesis-tex-03.png">

## Converting TGA or DDS to TEX:
To properly edit and export RE Engine textures it is highly recommended to use Photoshop, because of the channel packed nature of the textures and some plugins that will make editing textures easier. The following part will assume that you somewhat know your way around Photoshop and have a basic understanding of how textures work.

TGA is a lossless format and is overall a more consistent format to work with, it is also natively supported by Photoshop, the only downside is that TGA files are much larger than DDS files. On the other hand DDS is a lossy format, and you'll need either the [Intel Texture Works Plugin](https://www.intel.com/content/www/us/en/developer/articles/tool/intel-texture-works-plugin.html) or [Nvidia Texture Tools](https://developer.nvidia.com/texture-tools-exporter) to work with DDS files in Photoshop.

> [!warning]
> Also worth mentioning that in some rare cases, using TGA can cause some strange artifacting, this is more of an issue created by Noesis' BC7 encoder than the TGA format. In these cases, it is recommended to use DDS instead of TGA. This is how the artifacting looks like in-game:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-ddsvstga.png">

***

### TGA to TEX
* To import a TGA file just go to `File > Open` and select the file you wish to edit.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-01.png">

* Once imported you should see something like this: 
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-02.png">

* If you don't have the `Channels` tab you can enable it in `Window > Channels`
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-03.png">

* After you are done editing go to `File > Save a Copy` or use the hotkey `Alt + Ctrl + S`, for the Targa Options always select `32 bits/pixel`
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-04.png">

* Open the newly exported texture in Noesis and you should see something like this:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-05.png">

* Right click on the `.tga` file and select `Export` in the "Export Media" popup window choose the extension of the original `.tex` file. In this example we are converting to a RE7RT texture so `.35` will be set for the "Main output type"
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-06.png">

* In the "Export over tex" popup window select `Browse` and choose the **original** `.tex` file to export over by clicking `Open`. Click `OK` in the "Export over tex" window and you should be done.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-07.png">

***

### DDS to TEX
* To import a DDS file just go to `File > Open` and select the file you wish to edit.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-01.png">

* Once imported you should see something like this: 
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-08.png">

* If you don't have the `Channels` tab you can enable it in `Window > Channels`
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-03.png">

* After you are done editing go to `File > Save a Copy` or use the hotkey `Alt + Ctrl + S` and select `Intel® Texture Works (*.DDS;*.DDS)`
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-09.png">

* You'll come across a window with a bunch of settings to set for export.

* `Texture Type` should always be set to `Color + Alpha`, and `Mip Maps` should always be set to `Auto Generate`. `Compression` needs to be changed depending on the type of texture you're exporting.

### ALBM/ALBD
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-10.png">

### NRMR/ATOS/ATOC/NRRA/Any Texture Type that isn't an Albedo
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-11.png">


## Multiple ways to convert your DDS file(s) to TEX

### Blender

- Once [RE Mesh Editor](https://github.com/NSACloud/RE-Mesh-Editor) is installed, head to the `RE Mesh` tab in the N panel, change the `Active Game` to the game you want to export the texture to. Drag and drop the .DDS file(s) in the viewport, then select `Convert DDS/Tex Files`. You will find the .TEX files in the same directory as your original .DDS files.

https://github.com/user-attachments/assets/72c401d7-1b7b-4507-9735-90ea96e459a8

### Noesis

- Open the .DDS texture in Noesis and you should see something like this:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-12.png">

- Right click on the .dds file and select Export in the "Export Media" popup window choose the extension of the original .tex file. In this example we are converting to a RE4R texture so .143221013 will be set for the "Main output type"
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-13.png">

- In the "Export over tex" popup window select Browse and choose the original .tex file to export over by clicking Open. Click OK in the "Export over tex" window and you should be done.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/Photoshop/ree-textures-ps-14.png">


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

### ACOT - AlphaCavityOcclusionTranslucent
> Same as ATOC but the Green and Alpha channels are swapped.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-acot.png">

***

### ATOC - AlphaTranslucentOcclusionCavity
> Four mask textures where the Red channel stores an Alpha Transparency map, the Green channel stores a translucency map, the Blue channel stores an Ambient Occlusion map, while the Alpha channel stores a Cavity map.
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
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-atos.png">

***

### SCOT - SSSCavityOcclusionTranslucent
> Same as ACOT but the Red channel is now a Subsurface Scattering map.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-scot.png">

***

### EMI - EmissiveMask

***

### LYMO - LayerMaskOcclusion
> Three different mask textures and an AO map for the Alpha, most commonly used for environment assets.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-lymo.png">

***

### NRMR - NormalRoughness
> The normal map's format is DirectX. Which means that the Red channel corresponds to the X component of the surface normal vector and the Green channel to the Y component. The Blue channel would hold the Z component of the surface vector but since we are in 2D that is omitted and because of that it should be left as white.

> Normal Map Types that store the normal data in their Green and Alpha channels use normal vectors that are rotated by +45°, squared, and then multiplied by the sign of the normal vector.

<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrmr.png">

| Channel  | Texture |
| ------------- | ------------- |
| Red  | Normal X  |
| Green  | Normal Y  |
| Blue | N/A |
| Alpha | Roughness |
***

### NRRA - NormalRoughnessAlpha
> Same as NRRC but instead of a cavity map on the Blue channel it stores an alpha mask texture.

<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrra.png">

| Channel  | Texture |
| ------------- | ------------- |
| Red  | Roughness  |
| Green  | Normal Y  |
| Blue | Alpha |
| Alpha | Normal X |

***

### NRRC - NormalRoughnessCavity
> Mostly found in newer RE Engine titles and the first type of texture that doesn't follow the channel naming scheme.

<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrrc.png">

| Channel  | Texture |
| ------------- | ------------- |
| Red  | Roughness  |
| Green  | Normal Y  |
| Blue | Cavity |
| Alpha | Normal X |

***

### NRRO - NormalRoughnessOcclusion
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrro.png">

| Channel  | Texture |
| ------------- | ------------- |
| Red  | Roughness  |
| Green  | Normal Y  |
| Blue | Ambient Occlusion |
| Alpha | Normal X |

***

### NRRT - NormalRoughnessTranslucent 
> Same as NRRC but instead of a cavity map on the Blue channel it stores a translucency mask texture.

<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-nrrt.png">

| Channel  | Texture |
| ------------- | ------------- |
| Red  | Roughness  |
| Green  | Normal Y  |
| Blue | Translucency |
| Alpha | Normal X |

***

### OCSD - OcclusionCavitySubSurfaceScatteringDetail
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-ocsd.png">

***

### OCTD - OcclusionCavityTranslucentDetail
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-octd.png">

***

### VECM - VectorMask
> One of the rarest texture types in RE Engine games, where the RGB channels are used to store vector directions and the Alpha channel is used as mask.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/Textures/ree-textures-vecm.png">

***
<kbd> <br> [Back to Top](#about-re-engine-textures) <br> </kbd>
<kbd> <br> [Return to Home Page](https://github.com/Modding-Haven/REEngine-Modding-Documentation/wiki) <br> </kbd>