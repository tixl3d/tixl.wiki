#  __MakeTileableImageAdvanced__
in [Lib.image.transform](lib)

___

Makes an incoming image tileable based on linear edge Falloff combined with a tweakable noise pattern that can also be animated.
Useful to avoid visible repetitive patterns that can happen with the similar and simpler[MakeTileableImage].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ImageA__ (Texture2D)|-|
|__EdgeFallOff__ (Single)|Defines the size / length of the transition|
|__TilingMode__ (Int32)|Defines how the image is tiled:<BR/><BR/>0 = No Tiling<BR/>1 = horizontal tiling only<BR/>2 = vertical tiling only<BR/>3 = Vertical and horizontal tiling|
|__AddNoiseToTransition__ (Boolean)|Enables / disables a noise pattern in the transition|
|__FadeOut__ (Single)|Defines the subtlety / how intense the noise pattern is shown in the tiling.|
|__Scale__ (Single)|Defines the size of the noise pattern|
|__Phase__ (Single)|Can be used to randomly change the noise pattern.<BR/>Can also be animated (for example with [Time]...)|
## Outputs
|Name|Type|
|----|---|
|__Selected__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
