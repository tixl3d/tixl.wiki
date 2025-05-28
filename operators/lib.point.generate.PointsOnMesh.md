#  __PointsOnMesh__
in [Lib.point.generate](lib)

___

Get evenly distributed points on a mesh. Note that the initial evaluation of the mesh is extremely slow and should not be done on every frame.

Useful combinations [LoadObj] and [DrawPoints]

Similar Operators:
To create a point at each vertex of the connected mesh [MeshVerticesToPoints] can be used.
To create a point at each face of the connected mesh [MeshFacesPoints] can be used.

Similar: [GridPoints], [RadialPoints], [SpherePoints],

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Mesh__ (MeshBuffersRequired)|Mesh Input via [LoadObj] for example|
|__Count__ (Int32)|Defines the amount of points that are spawning on the surface|
|__Seed__ (Single)|Seed to randomize the position of the points|
|__Texture__ (Texture2D)|Defines the color of the points via an image operator like [LoadImage] for example|
|__UseVertexSelection__ (Boolean)|Defines whether an operator set in between, such as [SelectVertices], is taken into account.|
|__IsEnabled__ (Boolean)|Toggle on / off|
## Outputs
|Name|Type|
|----|---|
|__ResultPoints__|T3.Core.DataTypes.BufferWithViews|
|__Colors__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
