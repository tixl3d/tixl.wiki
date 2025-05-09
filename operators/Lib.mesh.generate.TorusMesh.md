#  __TorusMesh__
in [Lib.mesh.generate](lib)

___

Generates a procedural three-dimensional torus mesh which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.
Also known as: Donut

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].
To import static 3D meshes from other programs refer to [LoadObj].

___

## Input Parameters
| Name (Relevancy & Type)  | Description                                                                                     |
| ------------------------ | ----------------------------------------------------------------------------------------------- |
| __Radius__ (Single)      | Ring size.                                                                                      |
| __Thickness__ (Single)   | Ring thickness.                                                                                 |
| __Segments__ (Int2)      | Controls the tesselation.<BR/>1. Along the Radius.<BR/>2. Along the Thickness.                  |
| __Spin__ (Vector2)       | Slides the geometry.<BR/>1. Along the Radius.<BR/>2. Around the Thickness.                      |
| __Fill__ (Vector2)       | Cuts and compresses / slides the geometry.<BR/>X. Along the Radius.<BR/>Y. Along the Thickness. |
| __SmoothAngle__ (Single) | Defines at what angle two adjacent faces share a smoothing group.                               |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
