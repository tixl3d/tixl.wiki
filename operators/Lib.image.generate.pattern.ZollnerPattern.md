#  __ZollnerPattern__
in [Lib.image.generate.pattern](lib)

___

Creates an image for a optical illusion.

Originally programmed for [WorksForEverybody]

Other interesting patterns can be generated with [SinForm] [ZollnerPattern] [FraserGrid] [Raster] [CheckerBoard] [RyojiPattern2] [RyojiPattern1]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__Fill__ (Vector4)|Defines the color of the line|
|__Background__ (Vector4)|Defines the background color|
|__Stretch__ (Vector2)|Stretches the pattern on the x and y axis|
|__Offset__ (Vector2)|Transforms the pattern on the x and y axis|
|__Scale__ (Single)|Uniformly scales the Pattern|
|__Rotate__ (Single)|Rotates the pattern|
|__Feather__ (Single)|Smoothes the edges|
|__BarWidth__ (Single)|Defines the thickness of the center bars|
|__HookRotation__ (Single)|Shifts every second space between the bars|
|__HookLength__ (Single)|Defines the length of the hooks|
|__HookWidth__ (Single)|Defines the thickness of the hooks|
|__RowSwift__ (Single)|Shifts the picture elements with increasing intensity towards the edge|
|__RAffects_BarWidth__ (Single)|-|
|__GAffects_HookLength__ (Single)|-|
|__BAffects_HookRotation__ (Single)|-|
|__Resolution__ (Int2)|-|
|__AmplifyIllusion__ (Single)|Rotates bars in pairs in opposite directions|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
