#  __DrawMeshUnlit__
in [Lib.mesh.draw](lib)

___

Draws incoming geometry and meshnodes without any shading and according to the desired settings.

An interactive tutorial for the complete TiXL render pipeline can be found at [HowToDrawThings].

The most commonly used render methods are [Drawmesh], [DrawMeshUnlit] and [DrawMeshHatched] and [DrawMeshAtPoints].

They can then be combined with [SetMaterial], [SetFog], [SetPointLight] and many others to create the look of scenes.

___

## Input Parameters
| Name (Relevancy & Type)              | Description                                                                                                                                                                                                                                                         |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Mesh__ (MeshBuffersRequired)       | Input for Incoming Mesh Geometry                                                                                                                                                                                                                                    |
| __Color__ (Vector4)                  | Defines the shading color of the mesh.<BR/>If a [SetMaterial] is used it will be ignored.                                                                                                                                                                           |
| __BlendMode__ (Int32)                | Selects the Blendmode.                                                                                                                                                                                                                                              |
| __Culling__ (CullMode)               | Defines the transparency of the surfaces.<BR/>None: All surfaces are "bothsided" or always visible from all sides<BR/>Front: The normals are flipped (frontside is transparent / backside visible)<BR/>Back: Default (Frontside is visible / backside is invisible) |
| __EnableZTest__ (Boolean)            | This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                                                                |
| __EnableZWrite__ (Boolean)           | This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                                                                |
| __Texture__ (Texture2DRelevant)      | Texture Input from [LoadImage].                                                                                                                                                                                                                                     |
| __UseCubeMap__ (Boolean)             | Toggles wheter a Cubemap with [SetEnvironment] is used.                                                                                                                                                                                                             |
| __AlphaCutOff__ (Single)             | This value controls transparency if a texture containing an alpha channel is used.                                                                                                                                                                                  |
| __BlurLevel__ (Single)               | Defines how intensely the used texture is blurred.                                                                                                                                                                                                                  |
| __TextureWrap__ (TextureAddressMode) | -                                                                                                                                                                                                                                                                   |
## Outputs
| Name       | Type                      |
| ---------- | ------------------------- |
| __Output__ | T3.Core.DataTypes.Command |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
