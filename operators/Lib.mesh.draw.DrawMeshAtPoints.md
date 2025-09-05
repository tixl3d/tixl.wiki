#  __DrawMeshAtPoints__
in [Lib.mesh.draw](lib)

___

Draws PBR shaded instances of a mesh defined by the connected point buffer. It uses the current settings for material, point lights, fog, and environment. It can use the point's W attribute to control the size of the instances.

Check out the [HowToDrawThings] on how to set these up.

Also check out [DrawMesh] and [RepeatMeshAtPoints].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Input for incoming Points which are used to spawn meshes.|
|__Mesh__ (MeshBuffersRequired)|Input for incoming Mesh Geometry|
|__Size__ (Single)|Uniformly scales the meshes using the Points as center of scaling.|
|__ScaleFactor__ (Int32)|-|
|__UsePointScale__ (Boolean)|Defines whether the meshes are influenced/non-uniformly stretched by their points.|
|__Color__ (Vector4)|Defines the shading color of the mesh.<BR/>If a [SetMaterial] is used, these colors are multiplied with its settings.|
|__EnableZWrite__ (Boolean)|This defines whether the mesh covers itself or is covered by or covers other meshes.|
|__EnableZTest__ (Boolean)|This defines whether the mesh covers itself or is covered by or covers other meshes.|
|__BlendMode__ (Int32)|Selects the Blendmode.|
|__CullMode__ (CullMode)|Defines the transparency of the surfaces.<BR/><BR/>None: All surfaces are "bothsided" or always visible from all sides<BR/><BR/>Front: The normals are flipped (frontside is transparent / backside visible)<BR/><BR/>Back: Default (frontside is visible / backside is invisible)|
|__FillMode__ (Int32)|Toggles between colored Wireframe Rendering or default shading method.|
|__AlphaCutOff__ (Single)|This value controls transparency if a texture containing an alpha channel is used.|
|__ColorField__ (ShaderGraphNode)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
