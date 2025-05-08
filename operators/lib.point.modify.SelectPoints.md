#  __SelectPoints__
in [Lib.point.modify](lib)

___

Simulates a selection of points by setting the W attribute.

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
|__VolumeShape__ (Int32)|-|
|__VolumeCenter__ (Vector3)|-|
|__VolumeStretch__ (Vector3)|-|
|__VolumeScale__ (Single)|-|
|__VolumeRotate__ (Vector3)|-|
|__FallOff__ (Single)|-|
|__GainAndBias__ (Vector2)|-|
|__Scatter__ (Single)|-|
|__Phase__ (Single)|-|
|__Threshold__ (Single)|-|
|__Visibility__ (GizmoVisibility)|-|
|__DiscardNonSelected__ (Boolean)|Replace Points with a selection of 0.0 with line seperators. This can be relevant for instanciation on drawing connection lines between points.<BR/>This does NOT change the size of the buffer.|
|__SetW__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result2__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
