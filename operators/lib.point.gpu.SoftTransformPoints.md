#  __SoftTransformPoints__
in [lib.point.gpu](lib)

___

Transforms points inside a volume. Experimenting with different FallOff parameters can provide a wide variety of effects.

We provide the rotation not as 3 combined euler angles to allow multiple revolutions.

This Operator is almost identical to combining [SelectPoints] -> [TransformPoints]. 


___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Points__|T3.Core.DataTypes.BufferWithViews|Optional|
|__Translate__|System.Numerics.Vector3|Optional|
|__Stretch__|System.Numerics.Vector3|Optional|
|__Scale__|System.Single|Optional|
|__Rotate__|System.Numerics.Vector3|Optional|
|__VolumeType__|System.Int32|Optional|
|__VolumeCenter__|System.Numerics.Vector3|Optional|
|__VolumeStretch__|System.Numerics.Vector3|Optional|
|__VolumeSize__|System.Single|Optional|
|__FallOff__|System.Single|Optional|
|__Bias__|System.Single|Optional|
|__Dither__|System.Single|Optional|
|__UseWAsWeight__|System.Boolean|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
