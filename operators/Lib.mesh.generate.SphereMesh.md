#  __SphereMesh__
in [Lib.mesh.generate](lib)

___

Generates a procedural three-dimensional UV sphere mesh which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].
To import static 3D meshes from other programs refer to [LoadObj].



___

## Input Parameters
| Name (Relevancy & Type) | Description                                                                                                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Radius__ (Single)     | Controls the size.                                                                                                                                                          |
| __Segments__ (Int2)     | Controls the quantity of segments.<BR/>The first value controls the division along the equator of the sphere.<BR/>The second value controls the division from pole to pole. |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
