#  __RemapColor__
in [lib.img.adjust](lib)

___

Replaces the colors of an image with a gradient based on its brightness. This can be used to emulate gradient curves or level adjustments.

Note: The gradient's alpha channel can control the intensity of the effect.

Also consider using [Tint].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__Resolution__ (Int2)|-|
|__Gradient__ (Gradient)|-|
|__DontColorAlpha__ (Boolean)|-|
|__Mode__ (Int32)|-|
|__Bias__ (Single)|-|
|__Cycle__ (Single)|-|
|__WrapMode__ (TextureAddressMode)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
