#  __CubeMesh__
in [Lib.mesh.generate](lib)

___

Generates a procedural three-dimensional mesh which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].
To import static 3D meshes from other programs refer to [LoadObj].

___

## Input Parameters
| Name (Relevancy & Type) | Description                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Segments__ (Int3)     | Amount of segments from left to right / top to bottom / front to back.                                                                                  |
| __Stretch__ (Vector3)   | Scales the size X (width) Y (height) Z (depth)                                                                                                          |
| __Scale__ (Single)      | Uniformly scales the mesh                                                                                                                               |
| __Pivot__ (Vector3)     | Offsets the position of the pivotpoint (center).<BR/><BR/>This is helpful to change the point around which the cube rotates / along which it is scaled. |
| __Center__ (Vector3)    | Transforms the position of the pivot                                                                                                                    |
| __Rotation__ (Vector3)  | Rotates the Mesh                                                                                                                                        |
| __TexCoord__ (Int32)    | Alternative UV Maps                                                                                                                                     |
| __Margin__ (Single)     | Padding between UV islands                                                                                                                              |
| __TexCoord2__ (Int32)   | Alternative UV Maps                                                                                                                                     |
| __Margin2__ (Single)    | Padding between UV islands                                                                                                                              |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
