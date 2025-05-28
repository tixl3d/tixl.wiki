#  __AdjustColors__
in [Lib.image.color](lib)

___

Adjusts various color properties of the incoming image and adds a slight vignette.

Operator with more options that also allows objects far away from the camera to be colored differently than close objects: [ColorGradeDepth]

Also consider using [ColorGrade].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__Colorize__ (Vector4)|-|
|__Saturation__ (Single)|-|
|__Hue__ (Single)|-|
|__Contrast__ (Single)|-|
|__Exposure__ (Single)|-|
|__Brightness__ (Single)|-|
|__PreventClamping__ (Vector2)|-|
|__Vignette__ (Single)|-|
|__OrangeTeal__ (Single)|-|
|__Background__ (Vector4)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
