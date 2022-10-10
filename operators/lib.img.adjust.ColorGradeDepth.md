#  __ColorGradeDepth__
in [lib.img.adjust](lib)

___

A advanced color grade that uses a depth buffer based gradient look for additional effects.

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
|__DepthBuffer__|SharpDX.Direct3D11.Texture2D|Required|
|__Gradient__|T3.Core.DataTypes.Gradient||
|__GradientDepthRange__|System.Numerics.Vector2||
|__CamNearFarClip__|System.Numerics.Vector2||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
