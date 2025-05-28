#  __SelectPointsWithField__
in [Lib.point.modify](lib)

___

Allows to select and add values to points in 3D space via SDF Objects / Fields.
Similar to [SelectPoints].
Needs any SDF such as [BoxSDF], [ChainLinkSDF], [FractalSDF] as an Input to select the points.
And any form of points such as: [GridPoints], [RadialPoints], [SpherePoints], [PointsOnMesh] etc.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Strength__ (Single)|-|
|__StrengthFactor__ (Int32)|-|
|__WriteTo__ (Int32)|-|
|__Mode__ (Int32)|-|
|__ClampResult__ (Boolean)|-|
|__BiasAndGain__ (Vector2)|-|
|__Scatter__ (Single)|-|
|__DiscardNonSelected__ (Boolean)|-|
|__Field__ (ShaderGraphNodeRequired)|-|
|__FieldValueRange__ (Vector2)|-|
## Outputs
|Name|Type|
|----|---|
|__Result2__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
