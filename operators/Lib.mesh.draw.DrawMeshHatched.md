#  __DrawMeshHatched__
in [Lib.mesh.draw](lib)

___

Draws incoming geometry and meshnodes in an abstract shading style.

An interactive tutorial for the complete TiXL render pipeline can be found at [HowToDrawThings].

The most commonly used render methods are [Drawmesh], [DrawMeshUnlit] and [DrawMeshHatched] and [DrawMeshAtPoints].

They can then be combined with [SetMaterial], [SetFog], [SetPointLight] and many others to create the look of scenes.

___

## Input Parameters
| Name (Relevancy & Type)          | Description                                                                                                                                                                                                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __ColorHighlight__ (Vector4)     | Defines the color in which the bright areas / lines are displayed.                                                                                                                                                                                                  |
| __ColorShade__ (Vector4)         | Defines the color in which the dark / shaded areas are displayed                                                                                                                                                                                                    |
| __LineWidth__ (Single)           | Thickness of the Lines / Highlighted areas                                                                                                                                                                                                                          |
| __FollowSurface__ (Single)       | Defines how strongly the lines follow the surface of the mesh.<BR/><BR/>Low values: The lines mainly follow the angle of the view.<BR/>High values: Lines also increasingly flow along the surfaces of the mesh                                                     |
| __OffsetDirection__ (Single)     | Rotates the alignment of the lines.                                                                                                                                                                                                                                 |
| __RandomFaceDirection__ (Single) | Randomly rotates all lines on all faces.                                                                                                                                                                                                                            |
| __RandomFaceLighting__ (Single)  | Brightens random faces to varying degrees.                                                                                                                                                                                                                          |
| __Shading__ (Gradient)           | Defines the gradient between highlight and shade-colors                                                                                                                                                                                                             |
| __Culling__ (CullMode)           | Defines the transparency of the surfaces.<BR/>None: All surfaces are "bothsided" or always visible from all sides<BR/>Front: The normals are flipped (frontside is transparent / backside visible)<BR/>Back: Default (Frontside is visible / backside is invisible) |
| __EnableZTest__ (Boolean)        | This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                                                                |
| __EnableZWrite__ (Boolean)       | This defines whether the mesh covers itself or is covered by or covers other meshes.                                                                                                                                                                                |
| __ColorMap__ (Texture2D)         | Texture Input from [LoadImage].                                                                                                                                                                                                                                     |
| __Mesh__ (MeshBuffersRequired)   | Input for Incoming Mesh Geometry                                                                                                                                                                                                                                    |
## Outputs
| Name       | Type                      |
| ---------- | ------------------------- |
| __Output__ | T3.Core.DataTypes.Command |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
