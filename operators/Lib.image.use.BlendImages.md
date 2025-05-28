#  __BlendImages__
in [Lib.image.use](lib)

___

Blends the connected input images with cross-fading and using a float index.

Please note: this will lead to inconsistent behavior if used with images of varying resolution unless you set an explicit resolution.

Also see: [PickTexture]


All blend ops and similar: [BlendImages] [Blend] [BlendWithMask] [Combine3Images]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__BlendFraction__ (Single)|-|
|__Input__ (Texture2DRequired)|-|
|__Resolution__ (Int2)|-|
## Outputs
|Name|Type|
|----|---|
|__OutputImage__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
