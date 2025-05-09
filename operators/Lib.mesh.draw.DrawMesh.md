#  __DrawMesh__
in [Lib.mesh.draw](lib)

___

Uses PBR rendering to draw incoming geometry and meshnodes according to the desired settings.
For convenience TiXL adds a default reflection and two point lights attached to the camera to a RenderTarget. You can override these by adding [SetEnvironment] and [SetMaterial] operators further up (further right) in your graph.
You can adjust various parameters to achieve wireframe or both sided rendering.

An interactive tutorial for the complete TiXL render pipeline can be found at [HowToDrawThings].

The most commonly used render methods are [Drawmesh], [DrawMeshUnlit] and [DrawMeshHatched] and [DrawMeshAtPoints].

They can then be combined with [SetMaterial], [SetFog], [SetPointLight] and many others to create the look of scenes.

___

## Input Parameters
| Name (Relevancy & Type)             | Description                                                                                                                                                                                                                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Mesh__ (MeshBuffersRequired)      | Input for Incoming Mesh Geometry                                                                                                                                                                                                                                                             |
| __Color__ (Vector4)                 | Defines the shading color of the mesh.<BR/>If a [SetMaterial] is used, these colors are multiplied with its settings.                                                                                                                                                                        |
| __AlphaCutOff__ (Single)            | This value controls transparency if a texture containing an alpha channel is used.                                                                                                                                                                                                           |
| __BlendMode__ (Int32)               | Selects the Blendmode.                                                                                                                                                                                                                                                                       |
| __FillMode__ (Int32)                | Toggles between colored Wireframe Rendering or default shading method.                                                                                                                                                                                                                       |
| __Culling__ (CullMode)              | Defines the transparency of the surfaces.<BR/>None: All surfaces are "bothsided" or always visible from all sides<BR/>Front: The normals are flipped (frontside is transparent / backside visible)<BR/>Back: Default (Frontside is visible / backside is invisible)                          |
| __EnableZTest__ (Boolean)           | If enabled discards fragments sorted out by z-buffer.<BR/><BR/>This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                          |
| __EnableZWrite__ (Boolean)          | This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                                                                                         |
| __Filter__ (Filter)                 | Defines the mode for texture filtering                                                                                                                                                                                                                                                       |
| __WrapMode__ (TextureAddressMode)   | Defines how the texture behaves when repeated.<BR/><BR/>Wrap: The texture repeats itself continuously<BR/>Mirror: The texture is mirrored and repeats infinitely.<BR/>Clamp: The texture is cut off at the edge<BR/>Border: Unclear<BR/>MirrOnce: The texture is mirrored once, then cut off |
| __UseMaterialId__ (String)          | -                                                                                                                                                                                                                                                                                            |
| __FragmentField__ (ShaderGraphNode) | An optional shader graph with a color function. <BR/><BR/>It will use the world position.xyz to generate a color that is multiplied before drawing the fragment.<BR/>Try [SphereField]->[SdfToColor]->.FragmentField.                                                                        |
## Outputs
| Name       | Type                      |
| ---------- | ------------------------- |
| __Output__ | T3.Core.DataTypes.Command |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
