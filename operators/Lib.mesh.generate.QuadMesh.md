#  __QuadMesh__
in [Lib.mesh.generate](lib)

___

Generates a procedural three-dimensional tesselated mesh which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.
Also known as: Plane, Quad

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].
To import static 3D meshes from other programs refer to [LoadObj].

Also consider using [CylinderMesh].



___

## Input Parameters
| Name (Relevancy & Type) | Description                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Segments__ (Int2)     | Defines the tesselation<BR/>X: Left to Right <BR/>Y: Top to Bottom                                                                                      |
| __Stretch__ (Vector2)   | Controls the scaling:<BR/>X: Width<BR/>Y: Height                                                                                                        |
| __Scale__ (Single)      | -                                                                                                                                                       |
| __Pivot__ (Vector2)     | Offsets the position of the pivotpoint (center).<BR/><BR/>This is helpful to change the point around which the Mesh rotates / along which it is scaled. |
| __Center__ (Vector3)    | Transforms the position of the pivot                                                                                                                    |
| __Rotation__ (Vector3)  | Rotates the Mesh                                                                                                                                        |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
