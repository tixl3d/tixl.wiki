#  __SoftTransformPoints__
in [Lib.point.transform](lib)

___

Transforms points inside a volume. Experimenting with different FallOff parameters can provide a wide variety of effects.

We provide the rotation not as three combined Euler angles to allow multiple revolutions.

This Operator is almost identical to combining [SelectPoints] -> [TransformPoints].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Amount__ (Single)|-|
|__Translate__ (Vector3)|-|
|__Dither__ (Single)|-|
|__Stretch__ (Vector3)|-|
|__Scale__ (Single)|-|
|__Rotate__ (Vector3)|-|
|__ScaleW__ (Single)|-|
|__OffsetW__ (Single)|-|
|__VolumeCenter__ (Vector3)|-|
|__VolumeType__ (Int32)|-|
|__VolumeStretch__ (Vector3)|-|
|__VolumeSize__ (Single)|-|
|__FallOff__ (Single)|-|
|__Bias__ (Single)|-|
|__UseWAsWeight__ (Boolean)|-|
|__Visibility__ (GizmoVisibility)|-|
|__GainAndBias__ (Vector2)|-|
|__StrengthFactor__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
