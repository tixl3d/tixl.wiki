#  __Grain__
in [Lib.image.generate.noise](lib)

___

Adds animated image pixel noise similar to that of an analog TV or film grain.

ProTip: While this effect can be used in real-time applications at virtually no cost, it can have a significant negative impact on the effectiveness of image and video compression methods.

- This means that video streams and video files can lose quality and require more bandwidth or memory. 
- Individual videos and image sequences can require considerably more storage space.

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__Amount__ (Single)|Controls the intensity of the image noise.|
|__Color__ (Single)|Controls the saturation of the noise.<BR/><BR/>0: monochromatic noise<BR/>5: Colored Noise as in old TV Sets|
|__Exponent__ (Single)|Controls the Exponent|
|__Brightness__ (Single)|Controls the image brightness|
|__Speed__ (Single)|Controls the speed of the animation<BR/><BR/>Low values can look like noise in liquids<BR/><BR/>High Values (50 an up) can look like TV Static or Filmgrain|
|__Scale__ (Single)|Changes the size of the generated noise pattern / pixels.|
|__Resolution__ (Int2)|Can be used to override the default render size.|
|__GenerateMipmaps__ (Boolean)|Enables generation of mipmaps.<BR/><BR/>ProTip: This can be useful and produces better results, if "Grain" is not used as a pure posteffect, but is applied to a surface which is rendered in 3D space from different distances and angles. For example a television / CCTV screen during a fly-through.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
