#  __RemapColor__
in [lib.img.adjust](lib)

___

Replaces the colors of an image with a gradient depending on its brightness. 
This can be used to emulate gradient curves or level adjustments.

Note that you can use the gradient's alpha channel to control the intensity of the effect.

___

## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Image__|SharpDX.Direct3D11.Texture2D||
|__Resolution__|SharpDX.Size2||
|__Bias__|System.Single||
|__Gradient__|T3.Core.DataTypes.Gradient||
|__DontColorAlpha__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
