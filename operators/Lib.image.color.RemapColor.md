#  __RemapColor__
in [Lib.image.color](lib)

___

Replaces the colors of an image with a gradient based on its brightness. This can be used to emulate gradient curves or level adjustments or color cycling effects.

Tip: This operator can be used to simulate "adjustment curves" from image manipulation software when gradient interpolation is set to spline. 

Note: The gradient's alpha channel can control the intensity of the effect.

Also consider using [Tint].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__Gradient__ (Gradient)|-|
|__Mode__ (Int32)|-|
|__Exposure__ (Single)|-|
|__GainAndBias__ (Vector2)|-|
|__Cycle__ (Single)|-|
|__WrapMode__ (TextureAddressMode)|-|
|__DontColorAlpha__ (Boolean)|-|
|__Resolution__ (Int2)|-|
|__Repeat__ (Single)|-|
|__GradientSteps__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
