#  __HexGridPoints__
in [Lib.point.generate](lib)

___

Creates a buffer of GPU points distributed on a hexagonal grid.
Same as [GridPoints] with TilingMode set to 'HoneyCombs' (but with fewer options).

Tips:
- Set any of the counts to 1 to create a plane of points.

Needs a [DrawPoints], [DrawLines] or [DrawMeshAtPoints] or similar in order to become visible.

Similar: [RadialPoints], [SpherePoints], [PointsOnMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__CountX__ (Int32)|-|
|__CountY__ (Int32)|-|
|__CountZ__ (Int32)|-|
|__Size__ (Vector3)|-|
|__Scale__ (Single)|-|
|__Center__ (Vector3)|-|
|__W__ (Single)|-|
|__OrientationAxis__ (Vector3)|-|
|__OrientationAngle__ (Single)|-|
|__Pivot__ (Vector3)|-|
|__SizeMode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
