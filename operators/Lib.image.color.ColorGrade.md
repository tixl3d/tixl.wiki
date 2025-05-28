#  __ColorGrade__
in [Lib.image.color](lib)

___

Adjusts the color grading of the incoming image for the Gain (highlights), Gamma (mid-tones), and Lift (shadows).

Gray values are neutral. Alpha can be used to amplify the effect. Vignette color, size, and position can be used for additional effects.

Try:
- blending by hovering over presets while holding the ALT key.
- dragging the parameter color swatches vertically with the left and right mouse button to quickly adjust brightness and alpha.
- adding a [WaveForm2] operator to visualize the image properties.

Operator with more options that also allows objects far away from the camera to be colored differently than close objects: [ColorGradeDepth]

Also consider using [AdjustColors].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__PreSaturate__ (Single)|-|
|__Gain__ (Vector4)|-|
|__Gamma__ (Vector4)|-|
|__Lift__ (Vector4)|-|
|__VignetteColor__ (Vector4)|-|
|__VignetteRadius__ (Single)|-|
|__VignetteFeather__ (Single)|-|
|__VignetteCenter__ (Vector2)|-|
|__GenerateMipmaps__ (Boolean)|-|
|__ClampResult__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
