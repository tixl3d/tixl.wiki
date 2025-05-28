#  __MovePointsToCurveSpace__
in [Lib.point.transform](lib)

___

An advanced op that transforms points into a curved space defined by another set of points.

To understand what this op does, imaging a set of points within a "source space" of a certain extent and orientation. This operator bends the content of that space along a wire defined by a set of target points.
After that source axis will be located on the line.

This op requires a careful setup of the orientation of target points! Use [VisualizePoints] to make sure, that the target points face with the z-axis along the line (I.e. "forward" or "tangential").
You can use the [ResampleLinePoints] operator to recompute the orientation.

Similar to [MoveMeshToLinePoints]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SourcePoints__ (BufferWithViewsRequired)|The points that will be transformed.|
|__TargetPoints__ (BufferWithViewsRequired)|A point set that defines the target curve. These points MUST be oriented with their Z-axis along the line!|
|__Extent__ (Vector3)|The extend of the source volume. Increasing the extend will shrink the resulting geometry.<BR/>Enable gizmo visualization to see it.|
|__Pivot__ (Vector3)|An optional offset on the source space.|
|__SourceAlignment__ (Int32)|The axis that will become the center of the curve.|
|__Range__ (Single)|The range of the curve that will be used for mapping.|
|__Offset__ (Single)|Slides the points along the curve. This is similar to adjusting the corresponding axis of Pivot parameter.|
|__Scale__ (Single)|Scale of the resulting space.|
|__AtBoundaries__ (Int32)|Defines what happens outside the source space bounds.|
|__Visibility__ (GizmoVisibility)|-|
## Outputs
|Name|Type|
|----|---|
|__ResultPoints__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
