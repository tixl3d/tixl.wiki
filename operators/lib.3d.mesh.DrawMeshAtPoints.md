#  __DrawMeshAtPoints__
in [lib.3d.mesh](lib)

___

Draws a clone of the mesh at each GPoint, without instancing the mesh. See also [RepeatMeshAtPoints].

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Color__|System.Numerics.Vector4||
|__Size__|System.Single||
|__EnableZWrite__|System.Boolean||
|__EnableZTest__|System.Boolean||
|__BlendMode__|System.Int32||
|__Mesh__|T3.Core.DataTypes.MeshBuffers|Required|
|__CullMode__|SharpDX.Direct3D11.CullMode||
|__UseWForSize__|System.Boolean||
|__AlphaCutOff__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
