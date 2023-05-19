#  __RepeatAtGPoints__
in [lib.point.generate](lib)

___

Repeats a list of GPU points at positions provided by another list of points. The orientation of the target points can be applied, so this operator can be used to create point instanciation.

If the .ApplyTargetScaleW parameter is activated, the .W attribute of the target points is used as a scale factor.

___

## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GTargets__|T3.Core.DataTypes.BufferWithViews|Required|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__ApplyTargetOrientation__|System.Boolean||
|__ApplyTargetScaleW__|System.Boolean||
|__MultiplyTargetW__|System.Boolean||
|__Scale__|System.Single||
|__ConnectLines__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
