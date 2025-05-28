#  __UseFallbackTexture__
in [Lib.image.use](lib)

___

Automatically replaces a non-loadable texture with a predefined backup. 
For example to define a backup if a [LoadImageFromUrl] cannot be reached due to a lack of Internet.

Needs a [LoadImage].

Useful combinations: [UnsplashAPI]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__TextureA__ (Texture2DRequired)|Main Texture input|
|__Fallback__ (Texture2DRequired)|Input for Backup / Fallback texture|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
