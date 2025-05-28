#  __MeshProjectUV__
in [Lib.mesh.modify](lib)

___

Overwrites the existing UV coordinates with planar mapping.

Becomes visible with [DrawMesh].

To manipulate existing UV Coordinates see [TransformMeshUVs].


Also see [ReprojectToUV].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Mesh__ (MeshBuffers)|-|
|__Translate__ (Vector3)|Moves the position of the planar mapping|
|__Rotate__ (Vector3)|Rotates the planar mapping|
|__Stretch__ (Vector3)|Scales the mapping of the individual axes|
|__Scale__ (Single)|Uniformly scales the mapping|
|__ToTexCoord2__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
