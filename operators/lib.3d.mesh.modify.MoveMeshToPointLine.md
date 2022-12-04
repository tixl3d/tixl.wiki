#  __MoveMeshToPointLine__
in [lib.3d.mesh.modify](lib)

___

Deforms a mesh in world space origin along a line define by points.

It maps the geometry to the complete range of all points. Use the range parameter to squeeze the geometry to the correct ration.
Use the Offset parameter to shift the object along the line.
The Scale parameter can help to adjust the overall scale of the geometry.


___

## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__InputMesh__|T3.Core.DataTypes.MeshBuffers|Required|
|__Points__|T3.Core.DataTypes.BufferWithViews|Required|
|__Range__|System.Single||
|__Offset__|System.Single||
|__Scale__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
