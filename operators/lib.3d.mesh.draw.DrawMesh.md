#  __DrawMesh__
in [lib.3d.mesh.draw](lib)

___

Uses PBR rendering to draw a mesh using the current settings for material, fog, point lights, transform and camera. For convenience Tooll adds a default reflection and two point lights attached to the camera to a RenderTarget. You can override these by adding [SetEnvironment] and [SetMaterial] operators further up (further right) in your graph.

You can adjust various parameters to achieve wireframe or both sided rendering.

Also take a look at [DrawMeshAtPoints], [DrawMeshUnlit], [DrawMeshHashed] and the [HowToDrawThings] playground.

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Color__|System.Numerics.Vector4||
|__Mesh__|T3.Core.DataTypes.MeshBuffers|Required|
|__BlendMode__|System.Int32||
|__Culling__|SharpDX.Direct3D11.CullMode||
|__EnableZTest__|System.Boolean||
|__EnableZWrite__|System.Boolean||
|__AlphaCutOff__|System.Single||
|__FillMode__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
