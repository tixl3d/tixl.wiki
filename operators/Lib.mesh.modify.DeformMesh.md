#  __DeformMesh__
in [Lib.mesh.modify](lib)

___

Spherize, Taper and Twist. It works better if your mesh has a high density of vertices.
(such as a [CubeMesh] with 64 segments on each axis for example)

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Mesh__ (MeshBuffersRequired)|-|
|__UseVertexSelection__ (Boolean)|-|
|__ShowPivots__ (Boolean)|-|
|__Spherize__ (Single)|-|
|__Radius__ (Single)|-|
|__Pivot__ (Vector3)|Pink cross, center of Spherize|
|__Taper__ (Single)|-|
|__TaperAxis__ (Int32)|-|
|__AmountPerAxis__ (Vector2)|-|
|__Twist__ (Single)|-|
|__TwistAxis__ (Int32)|-|
|__TwistPivot__ (Vector3)|Blue cross, origin of twist deformation|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
