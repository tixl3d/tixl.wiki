#  __RepeatAtGPoints__
in [Lib.point.generate](lib)

___

Repeats a list of GPU points at positions provided by another list of points. The orientation of the target points can be applied, so this operator can be used to create point instanciation.

If the ApplyTargetScaleW parameter is activated, the W attribute of the target points is used as a scale factor.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GTargets__ (BufferWithViewsRequired)|-|
|__GPoints__ (BufferWithViewsRequired)|-|
|__CombineMode__ (Int32)|-|
|__Scale__ (Single)|-|
|__ScaleFactor__ (Int32)|-|
|__SetF1To__ (Int32)|-|
|__SetF2To__ (Int32)|-|
|__ApplyPointScale__ (Boolean)|-|
|__ApplyOrientation__ (Boolean)|-|
|__AddSeparators__ (Boolean)|-|
|__ApplyTargetScaleW__ (Boolean)|-|
|__MultiplyTargetW__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
