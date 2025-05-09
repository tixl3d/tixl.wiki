#  __DrawScene__
in [Lib.render.scene](lib)

___

Draw the connected SceneSetup.

You can use [LoadGltfScene] to load an scene.

___

## Input Parameters
| Name (Relevancy & Type)           | Description                                                                                                                                                                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Scene__ (SceneSetupRequired)    | Scene Input from [LoadGltfScene]-Op                                                                                                                                                                                                                                 |
| __Color__ (Vector4)               | Defines the color and alpha with which the loaded scene is colored / changed.                                                                                                                                                                                       |
| __UseSceneMaterials__ (Boolean)   | If enabled TiXL uses the materials from the SceneSetup. <BR/>If disabled these materials are ignore and the the material define by [SetMaterial] in the context will be used.                                                                                       |
| __UseMaterialId__ (String)        | If Scene material are disabled you can select a context material defined with [DefineMaterials].                                                                                                                                                                    |
| __BlendMode__ (Int32)             | Defines how the scene / geometry / materials are rendered.                                                                                                                                                                                                          |
| __FillMode__ (Int32)              | Defines whether the surfaces are rendered normally or as wireframe (with colors of the materials).                                                                                                                                                                  |
| __Culling__ (CullMode)            | Defines the transparency of the surfaces.<BR/>None: All surfaces are "bothsided" or always visible from all sides<BR/>Front: The normals are flipped (frontside is transparent / backside visible)<BR/>Back: Default (Frontside is visible / backside is invisible) |
| __EnableZTest__ (Boolean)         | If enabled discards fragments sorted out by z-buffer.<BR/><BR/>This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                 |
| __EnableZWrite__ (Boolean)        | This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                                                                |
| __AlphaCutOff__ (Single)          | Defines the threshold value from which a transparent surface is rendered as such                                                                                                                                                                                    |
| __Filter__ (Filter)               | Defines which filter method is used to render the textures.                                                                                                                                                                                                         |
| __WrapMode__ (TextureAddressMode) | Defines how a texture is displayed at the edge when repeated.                                                                                                                                                                                                       |
## Outputs
| Name       | Type                      |
| ---------- | ------------------------- |
| __Output__ | T3.Core.DataTypes.Command |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
