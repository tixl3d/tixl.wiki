#  __ResampleLinePoints__
in [Lib.point.modify](lib)

___



___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Count__ (Int32)|The number of resulting points.|
|__RangeMode__ (Int32)|-|
|__SampleRange__ (Vector2)|-|
|__SmoothDistance__ (Single)|The smoothing distinces for sampling. E.g. 1 rounding over the neighbour points. 2 rounding across two neighours, etc.|
|__Samples__ (Int32)|The sample count used for smoothing out the result. <BR/>Because higher values can have a significant performance impact, the max count is 10.|
|__Rotation__ (Int32)|Defines how rotation of the interpolated points is computed. <BR/>This rotation can be relevant when resulting points are used for instantiating or repeating other points.<BR/><BR/>In some situations, the rotation is already inconsistent, e.g. when the position of the points has be randomized without adjusting the rotation. In this case, recomputing the rotation from the line's tangent can be helpful.|
|__RotationUpVector__ (Vector3)|When using the "Recompute" rotation mode, this will be used as the up-vector to compute the normal direction of the line.<BR/>This basically defines how the line twists around its forward direction.<BR/><BR/>If the direction of the approaches the up vector, the result becomes unstable because of gimbal lock.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
