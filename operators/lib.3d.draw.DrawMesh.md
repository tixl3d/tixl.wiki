#  __DrawMesh__
in [lib.3d.draw](lib)

___

Uses PBR rendering to draw a mesh using the current settings for material, fog, point lights, transform and camera. For convenience Tooll adds a default reflection and two point lights attached to the camera to a RenderTarget. You can override these by adding [SetEnvironment] and [SetMaterial] operators further up (further right) in your graph.

You can adjust various parameters to achieve wireframe or both sided rendering.

Also take a look at [DrawMeshAtPoints], [DrawMeshUnlit], [DrawMeshHashed] and the [HowToDrawThings] playground.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Mesh__ (MeshBuffersRequired)|-|
|__Color__ (Vector4)|Additional color that gets multiplied on result of mesh material settings.|
|__BlendMode__ (Int32)|-|
|__Culling__ (CullMode)|-|
|__EnableZTest__ (Boolean)|If enabled discards fragments sorted out by by z-buffer.|
|__EnableZWrite__ (Boolean)|-|
|__AlphaCutOff__ (Single)|-|
|__FillMode__ (Int32)|-|
|__Filter__ (Filter)|-|
|__AddressU__ (TextureAddressMode)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
