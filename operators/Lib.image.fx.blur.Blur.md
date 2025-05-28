#  __Blur__
in [Lib.image.fx.blur](lib)

___

Blurs the incoming image

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Size__ (Single)|Defines the strength / radius of the blur|
|__Samples__ (Single)|Defines the number of iterations with which the image is blurred. <BR/><BR/>Higher values produce higher quality at the cost of computing speed.|
|__Offset__ (Single)|Offsets the brightness of the image|
|__Opacity__ (Single)|Changes the opacity / gamma of the image|
|__Resolution__ (Int2)|Overwrites / redefines the resolution of the incoming image|
|__Wrap__ (TextureAddressMode)|Defines what is displayed at the edge of the image or how it is repeated should it be cut off / offset over its borders.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
