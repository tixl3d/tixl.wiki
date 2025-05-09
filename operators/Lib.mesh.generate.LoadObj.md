#  __LoadObj__
in [Lib.mesh.generate](lib)

___

Loads a a mesh from an obj. file  by generating Vertex and Index buffers which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.
All surfaces must have valid UVs, otherwise they will appear black.

For a more comfortable import of 3d meshes (which also allows the import of already linked materials) use [LoadGltfScene] in combination with [DrawScene].

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].

To generate meshes procedurally with many adjustment options see [CubeMesh], [CylinderMesh], [QuadMesh], [SphereMesh] or [TorusMesh] etc.



___

## Input Parameters
| Name (Relevancy & Type)     | Description                                         |
| --------------------------- | --------------------------------------------------- |
| __Path__ (String)           | Use "..." to select a Wavefront .obj file to import |
| __UseGPUCaching__ (Boolean) | toggle GPU Caching                                  |
| __ClearGPUCache__ (Boolean) | enable and disable to clear gpu cache               |
| __SortVertices__ (Int32)    | check to sort vertices                              |
| __ScaleFactor__ (Single)    | Uniformly scales the loaded mesh                    |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
