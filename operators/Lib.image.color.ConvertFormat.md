#  __ConvertFormat__
in [Lib.image.color](lib)

___

Converts a Texture into another format. This can be useful to speed up video file rendering or to fix unsupported texture formats for [PlayVideo].

For fast video exporting use [B8G8R8A8_UNorm].

Please note: The ScaleImage is only experimental and will crop from the upper left corner.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__Format__ (Format)|-|
|__GenerateMipMaps__ (Boolean)|-|
|__ScaleFactor__ (Single)|-|
|__Enable__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
