#  __ColorGrade__
in [lib.img.adjust](lib)

___

Adjusts the color grading of the incoming image for the Gain (highlights), Gamma (mid tones), Lift (Shadows).

Gray values are neutral. Alpha can be used to amplify the effect. 
Vignette color, size and possition can be used for additional effects.

Try...
- ...blending by by hovering presets while holding the ALT key.
- ...dragging the parameter color swatches vertically with the left and right mouse button to quickly adjust brightness and alpha.
- ...adding a [WaveForm2] operator to visualize the image properties.

Also consider using [AdjustColors]


___

## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Texture2d__|SharpDX.Direct3D11.Texture2D|Required|
|__PreSaturate__|System.Single||
|__Gain__|System.Numerics.Vector4||
|__Gamma__|System.Numerics.Vector4||
|__Lift__|System.Numerics.Vector4||
|__VignetteColor__|System.Numerics.Vector4||
|__VignetteRadius__|System.Single||
|__VignetteFeather__|System.Single||
|__VignetteCenter__|System.Numerics.Vector2||
|__GenerateMipmaps__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
