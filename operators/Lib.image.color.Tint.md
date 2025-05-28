#  __Tint__
in [Lib.image.color](lib)

___

Tints the bright and dark colors of an image. This can be an easy method for subtle color corrections the achive a wide variety of conversion effects, like grayscale or threshold.


Also, see [RemapColor] for a similar operator.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__Amount__ (Single)|The strength of the effect. If fully applied the image will loose it's original color information and only the brightness information will be used to blend between the two color parameters.<BR/>Negative colors will reverse the effect.|
|__MapBlackTo__ (Vector4)|Dark colors will become this color.<BR/><BR/>Tip: You can use the alpha channel to create a masking effect.|
|__MapWhiteTo__ (Vector4)|Light colors will become this|
|__Exposure__ (Single)|A factor that is applied before using the brightness. This can be useful to constrain hdr colors with levels above 1 into the mapped range.|
|__ChannelWeights__ (Vector4)|A helper apply different weights to the input image color channels. This can be useful for creating more natural gray scale conversions or to only use the alpha channel.|
|__GainAndBias__ (Vector2)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
