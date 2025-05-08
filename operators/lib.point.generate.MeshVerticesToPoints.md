#  __MeshVerticesToPoints__
in [Lib.point.generate](lib)

___

Creates a point at each vertex of the connected mesh.
Intended as a helper method to analyze meshes.

Useful combinations [LoadObj], [DrawPoints] and grouped with [DrawMesh] with Fillmode set to 'Wireframe' (similar to [VisualizeMesh])

Similar Operators:
To create a point at each face center of the connected mesh [MeshFacesPoints] can be used.
To get evenly distributed points on a mesh [PointsOnMesh] can be used.

 

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Mesh__ (MeshBuffersRequired)|Mesh Input via [LoadObj]|
|__W__ (Single)|Defines W / the size of the points.|
|__OffsetByTBN__ (Vector3)|Moves the points along one of the axes of the normal|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
