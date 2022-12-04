#  __DrawMeshAtPoints__
in [lib.3d.mesh.draw](lib)

___

Draws PBR shaded instances of a mesh defined by the connected point buffer. It uses the current settings for material, point lights, fog and environment. It can use the point's W attribute to control the size of the instances.

Checkout the [HowToDrawThings] on how to set these up.

Also checkout [DrawMesh].

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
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
|__FillMode__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
