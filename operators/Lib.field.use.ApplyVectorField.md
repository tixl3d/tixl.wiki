#  __ApplyVectorField__
in [Lib.field.use](lib)

___

Applies a signed XYZ vector field by setting the rotation and F1 to a set of points.

Ideally this requires a _vector_ field, not a color or SDF, with signed vectors for the 3 axis in world space.

Also see [SdfToVector]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Strength__ (Single)|-|
|__StrengthFactor__ (Int32)|-|
|__Normalize__ (Boolean)|-|
|__VectorField__ (ShaderGraphNodeRequired)|-|
|__UpVector__ (Vector3)|-|
|__ClampLength__ (Single)|-|
|__ScaleLength__ (Single)|-|
|__SetFx1To__ (Int32)|-|
|__SetFx2To__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Result2__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
