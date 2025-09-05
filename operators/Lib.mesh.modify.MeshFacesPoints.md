#  __MeshFacesPoints__
in [Lib.mesh.modify](lib)

___

Set points at the "Inscribed Circle Center" of the mesh's faces, as the W attribute gets the radius. The size of each of the faces defines the size of the points. 

Useful combinations [LoadObj] and [DrawPoints] and more.

Similar Operators:
To create a point at each vertex of the connected mesh [MeshVerticesToPoints] can be used.
To get evenly distributed points on a mesh [PointsOnMesh] can be used.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputMesh__ (MeshBuffers)|Mesh input via [LoadObj] for example|
|__ScaleUniform__ (Single)|-|
|__Stretch__ (Vector3)|-|
|__ScaleWithFaceArea__ (Boolean)|-|
|__Fx1__ (Single)|Scales the W / size of the points.|
|__Fx2__ (Single)|-|
|__Color__ (Vector4)|Defines the color of the points|
|__Texture__ (Texture2D)|-|
|__OffsetByTBN__ (Vector3)|Moves the points along one of the axes of the normal|
|__OffsetScale__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
