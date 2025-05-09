#  __CylinderMesh__
in [Lib.mesh.generate](lib)

___

Generates a procedural three-dimensional mesh which can be rendered with [DrawMesh] , [DrawMeshUnlit] and [DrawMeshHatched] among others.

This mesh can be generated with or without closing caps. You can use the Height, Fill, and RadiusOffset parameters to generate things like pie charts, torus diagrams, cones, and other shapes.
Check the presets.

Tip:
- set the cap segments to 0 to skip drawing caps.
Also see [NGonMesh]

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToDrawThings].

It can also become the source for a particle system with [MeshVerticesToPoints] or [PointsOnMesh].
To import static 3D meshes from other programs refer to [LoadObj].



___

## Input Parameters
| Name (Relevancy & Type)   | Description                                                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Radius__ (Single)       | Defines the thickness of the Mesh                                                                                                                       |
| __RadiusOffset__ (Single) | Scales the radius of the surface on top in relation to the radius.                                                                                      |
| __Height__ (Single)       | Scales the height of the Mesh                                                                                                                           |
| __Rows__ (Int32)          | Defines the subdivisions in height                                                                                                                      |
| __Columns__ (Int32)       | Defines the subdivisions of the outer surface                                                                                                           |
| __CapSegments__ (Int32)   | Creates subdivisions on the top and bottom sides                                                                                                        |
| __Spin__ (Single)         | Rotates the Geometry around the center                                                                                                                  |
| __Twist__ (Single)        | Rotates the the surface on top in relation to the "Spin" setting                                                                                        |
| __Fill__ (Single)         | Cuts and compresses / slides the geometry along the radius                                                                                              |
| __Center__ (Vector3)      | -                                                                                                                                                       |
| __BasePivot__ (Single)    | Offsets the position of the pivotpoint (center).<BR/><BR/>This is helpful to change the point around which the cube rotates / along which it is scaled. |
| __Rotation__ (Vector3)    | Rotates the Mesh                                                                                                                                        |
## Outputs
| Name     | Type                          |
| -------- | ----------------------------- |
| __Data__ | T3.Core.DataTypes.MeshBuffers |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
