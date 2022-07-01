#  __RepeatAtGPoints__
in [lib.point.gpu](lib)

___

Repeats a list of GPU points at positions provided by another list of points. The orientation of the target points can be applied, so this operator can be used to create point instanciation.

If the .ApplyTargetScaleW parameter is activated, the .W attribute of the target points is used as a scale factor.

___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__GTargets__|T3.Core.DataTypes.BufferWithViews|Required|
|__ApplyTargetOrientation__|System.Boolean|Optional|
|__ApplyTargetScaleW__|System.Boolean|Optional|
|__MultiplyTargetW__|System.Boolean|Optional|
|__ConnectLines__|System.Int32|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
