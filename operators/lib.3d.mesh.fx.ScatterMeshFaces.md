#  __ScatterMeshFaces__
in [lib.3d.mesh.fx](lib)

___

This op is similar to [DisplaceMesh]. However it uses faces centers instead of the vertices, to can "scatters" a mesh while keeping the size of the individual faces.

Please note that this effects works best with flat shader meshes created by [SplitMeshVertices], because this operator will generate artefacts for Meshes that use shared vertices.


___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__InputMesh__|T3.Core.DataTypes.MeshBuffers|Optional|
|__Direction__|System.Int32|Optional|
|__Amount__|System.Single|Optional|
|__Rotate__|System.Single|Optional|
|__Push__|System.Single|Optional|
|__Shrink__|System.Single|Optional|
|__Scatter__|System.Single|Optional|
|__Distort__|System.Single|Optional|
|__NoiseAmount__|System.Single|Optional|
|__NoiseFrequency__|System.Single|Optional|
|__NoisePhase__|System.Single|Optional|
|__NoiseVariation__|System.Single|Optional|
|__UseVertexSelection__|System.Boolean|Optional|
|__AmountDistribution__|System.Numerics.Vector3|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
