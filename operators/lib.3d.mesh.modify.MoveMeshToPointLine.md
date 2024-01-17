#  __MoveMeshToPointLine__
in [lib.3d.mesh.modify](lib)

___

Deforms a mesh in world space origin along a line defined by points.

It maps the geometry to the complete range of all points. Use the range parameter to squeeze the geometry to the correct ratio.
Use the Offset parameter to shift the object along the line.
The Scale parameter can help adjust the overall scale of the geometry.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputMesh__ (MeshBuffersRequired)|-|
|__Points__ (BufferWithViewsRequired)|-|
|__Range__ (Single)|-|
|__Offset__ (Single)|-|
|__Scale__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
