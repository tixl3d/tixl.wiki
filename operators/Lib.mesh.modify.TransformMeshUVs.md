#  __TransformMeshUVs__
in [Lib.mesh.modify](lib)

___

Manipulates the existing UV coordinates of a mesh to change the mapping of textures.

Becomes visible with [DrawMesh].

To overwrite existing UV Coordinates with planar mapping see [MeshProjectUV] 


Also see [ReprojectToUV].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputMesh__ (MeshBuffersRequired)|-|
|__Translate__ (Vector3)|Moves the UV coordinates linearly|
|__Rotate__ (Vector3)|Rotates the UV coordinates|
|__Stretch__ (Vector3)|Scales the UV coordinates linearly per axis|
|__Uniformscale__ (Single)|Scales the UV coordinates linearly|
|__UseVertexSelection__ (Boolean)|Defines whether only selected vertices should be affected by the manipulation|
|__Pivot__ (Vector3)|Moves the center point of the UV manipulations for rotations or scaling|
|__TexCoord2__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
