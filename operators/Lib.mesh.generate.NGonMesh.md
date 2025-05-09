#  __NGonMesh__
in [Lib.mesh.generate](lib)

___

Generates a procedural flat circular mesh with a joined center vertex which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.
Also consider using [CylinderMesh].

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].
To import static 3D meshes from other programs refer to [LoadObj].



___

## Input Parameters
| Name (Relevancy & Type) | Description                                |
| ----------------------- | ------------------------------------------ |
| __Segments__ (Int32)    | Controls the tesselation.                  |
| __Radius__ (Single)     | Defines the Radius<BR/>                    |
| __Stretch__ (Vector2)   | Scales the Mesh<BR/>X: Width<BR/>Y: Height |
| __Center__ (Vector3)    | Transforms the position of the pivot       |
| __Rotation__ (Vector3)  | Rotates the Mesh                           |
| __TextureMode__ (Int32) | Select different UV Methods                |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
