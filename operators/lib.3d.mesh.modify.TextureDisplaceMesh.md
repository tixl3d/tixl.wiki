#  __TextureDisplaceMesh__
in [lib.3d.mesh.modify](lib)

___

Uses a projected texture with a normal map to dispace the mesh. 

This similar to [SamplePointAttributes].

___

## Outputs
|Name|Type|
|----|---|
|__DisplacedMesh__|T3.Core.DataTypes.MeshBuffers|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Center__|System.Numerics.Vector3||
|__Stretch__|System.Numerics.Vector2||
|__Scale__|System.Single||
|__TextureRotate__|System.Numerics.Vector3||
|__Amount__|System.Single||
|__AmountDistribution__|System.Numerics.Vector3||
|__RotationSpace__|System.Int32||
|__RotationLookupDistance__|System.Single||
|__UseVertexSelection__|System.Boolean||
|__TextureMode__|SharpDX.Direct3D11.TextureAddressMode||
|__Visibility__|T3.Core.Operator.GizmoVisibility||
|__Mesh__|T3.Core.DataTypes.MeshBuffers|Required|
|__Texture__|SharpDX.Direct3D11.Texture2D|Required|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
