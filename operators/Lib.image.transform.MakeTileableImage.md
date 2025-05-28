#  __MakeTileableImage__
in [Lib.image.transform](lib)

___

Makes an incoming image tileable based on linear edge Falloff.

This can be used to repeat an imported or generated texture infinitely without any obviously visible borders.

Also see [MakeTileableImageAdvanced] for a version with more options.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ImageA__ (Texture2D)|-|
|__EdgeFallOff__ (Single)|Defines the length / size of the transition|
|__TilingMode__ (Int32)|Defines how the image is tiled:<BR/><BR/>0 = No Tiling<BR/>1 = horizontal tiling only<BR/>2 = vertical tiling only<BR/>3 = Vertical and horizontal tiling|
|__IsEnabled__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Selected__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
