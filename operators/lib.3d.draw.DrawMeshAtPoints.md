#  __DrawMeshAtPoints__
in [lib.3d.draw](lib)

___

Draws PBR shaded instances of a mesh defined by the connected point buffer. It uses the current settings for material, point lights, fog and environment. It can use the point's W attribute to control the size of the instances.

Checkout the [HowToDrawThings] on how to set these up.

Also checkout [DrawMesh] and [RepeatMeshAtPoints].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|-|
|__Color__ (Vector4)|-|
|__Size__ (Single)|-|
|__EnableZWrite__ (Boolean)|-|
|__EnableZTest__ (Boolean)|-|
|__BlendMode__ (Int32)|-|
|__Mesh__ (MeshBuffersRequired)|-|
|__CullMode__ (CullMode)|-|
|__UseWForSize__ (Boolean)|-|
|__AlphaCutOff__ (Single)|-|
|__FillMode__ (Int32)|-|
|__UseExtend__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
