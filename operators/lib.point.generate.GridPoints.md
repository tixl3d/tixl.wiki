#  __GridPoints__
in [Lib.point.generate](lib)

___

Creates a buffer of GPU points distributed on a rectangular or hexagonal grid.

Tips:
- Set any of the counts to 1 to create a plane of points.
- Switch the SizeMode to set if the scaling refers to the padding between the points or the size of the volume.

Needs a [DrawPoints], [DrawLines] or [DrawMeshAtPoints] or similar in order to become visible.

Similar: [RadialPoints], [SpherePoints], [PointsOnMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__CountX__ (Int32)|-|
|__CountY__ (Int32)|-|
|__CountZ__ (Int32)|-|
|__SizeMode__ (Int32)|-|
|__Size__ (Vector3)|-|
|__Scale__ (Single)|-|
|__Center__ (Vector3)|-|
|__Pivot__ (Vector3)|-|
|__Tiling__ (Int32)|-|
|__PointScale__ (Single)|-|
|__F1__ (Single)|-|
|__F2__ (Single)|-|
|__Color__ (Vector4)|-|
|__OrientationAxis__ (Vector3)|-|
|__OrientationAngle__ (Single)|-|
|__W__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
