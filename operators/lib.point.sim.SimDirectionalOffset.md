#  __SimDirectionalOffset__
in [Lib.point.sim](lib)

___

Linearly offsets the incoming points along the defines axis.

Needs a [DrawPoints], [DrawLines] or [DrawMeshAtPoints] or similar in order to become visible.

Needs Points as a base for example: [RadialPoints], [SpherePoints], [PointsOnMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViews)|Point input|
|__Direction__ (Vector3)|Defines how much the Points are offsets on the given axis|
|__Amount__ (Single)|Defines the strength of the force|
|__RandomAmount__ (Single)|Randomized the force per point|
|__Mode__ (Int32)|Selects the mode|
|__ShowGizmo__ (GizmoVisibility)|Defines if and how the gizmo is shown in the Output View|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
