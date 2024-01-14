#  __SoftTransformPoints__
in [lib.point.transform](lib)

___

Transforms points inside a volume. Experimenting with different FallOff parameters can provide a wide variety of effects.

We provide the rotation not as 3 combined euler angles to allow multiple revolutions.

This Operator is almost identical to combining [SelectPoints] → [TransformPoints]. 


___

## Outputs
| Name       | Type                              |
| ---------- | --------------------------------- |
| __Output__ | T3.Core.DataTypes.BufferWithViews |
## Parameters
| Name              | Type                              | Relevancy |
| ----------------- | --------------------------------- | --------- |
| __Points__        | T3.Core.DataTypes.BufferWithViews |           |
| __Translate__     | System.Numerics.Vector3           |           |
| __Dither__        | System.Single                     |           |
| __Stretch__       | System.Numerics.Vector3           |           |
| __Scale__         | System.Single                     |           |
| __Rotate__        | System.Numerics.Vector3           |           |
| __ScaleW__        | System.Single                     |           |
| __OffsetW__       | System.Single                     |           |
| __VolumeCenter__  | System.Numerics.Vector3           |           |
| __VolumeType__    | System.Int32                      |           |
| __VolumeStretch__ | System.Numerics.Vector3           |           |
| __VolumeSize__    | System.Single                     |           |
| __FallOff__       | System.Single                     |           |
| __Bias__          | System.Single                     |           |
| __UseWAsWeight__  | System.Boolean                    |           |
| __Visibility__    | T3.Core.Operator.GizmoVisibility  |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
