#  __SpherePoints__
in [Lib.point.generate](lib)

___

Generates a sphere with evenly distributed points on its surface.

Needs a [DrawPoints], [DrawLines] or [DrawMeshAtPoints] or similar in order to become visible.

Similar: [GridPoints], [RadialPoints], [PointsOnMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Count__ (Int32)|Controls the amount of points distributed on the sphere|
|__Radius__ (Single)|Controls the radius of the sphere|
|__Center__ (Vector3)|Moves the center of the sphere|
|__StartAngle__ (Single)|Rotates the sphere|
|__Scatter__ (Single)|Shifts the points on the sphere with varying values<BR/><BR/>ProTip: If the points should leave the surface of the sphere [RandomizePoints] can be of help|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
