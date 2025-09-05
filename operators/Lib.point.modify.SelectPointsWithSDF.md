#  __SelectPointsWithSDF__
in [Lib.point.modify](lib)

___

Allows selecting and adding values to points in 3D space via SDF Objects/Fields.
Similar to [SelectPoints].
Needs any SDF such as [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input to select the points.
And any form of points such as: [GridPoints], [RadialPoints], [SpherePoints], [PointsOnMesh], etc.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__SdfField__ (ShaderGraphNodeRequired)|-|
|__Strength__ (Single)|-|
|__StrengthFactor__ (Int32)|-|
|__WriteTo__ (Int32)|-|
|__Mode__ (Int32)|-|
|__Mapping__ (Int32)|-|
|__Range__ (Single)|-|
|__Offset__ (Single)|-|
|__BiasAndGain__ (Vector2)|-|
|__Scatter__ (Single)|-|
|__ClampResult__ (Boolean)|-|
|__DiscardNonSelected__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result2__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
