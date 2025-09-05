#  __Sharpen__
in [Lib.image.fx.blur](lib)

___

Sharpens the incoming image.

Check out the [ReactionDiffusionExample] for a more advanced use case

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__SampleRadius__ (Single)|Defines the radius of the sharpen effect.<BR/>For normal image sharpening, small values are recommended (~1-3), larger radii are useful for more creative applications and image stylization.|
|__Strength__ (Single)|Defines how strongly the effect is applied.|
|__Clamping__ (Boolean)|Helps to get a smooth render for reaction diffusion|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
