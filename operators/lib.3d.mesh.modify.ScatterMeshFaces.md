#  __ScatterMeshFaces__
in [lib.3d.mesh.modify](lib)

___

This op is similar to [DisplaceMesh]. However it uses faces centers instead of the vertices, to can "scatters" a mesh while keeping the size of the individual faces.

Please note that this effects works best with flat shader meshes created by [SplitMeshVertices], because this operator will generate artefacts for Meshes that use shared vertices.


___

## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__InputMesh__|T3.Core.DataTypes.MeshBuffers||
|__Direction__|System.Int32||
|__Amount__|System.Single||
|__Rotate__|System.Single||
|__Push__|System.Single||
|__Shrink__|System.Single||
|__Scatter__|System.Single||
|__Distort__|System.Single||
|__NoiseAmount__|System.Single||
|__NoiseFrequency__|System.Single||
|__NoisePhase__|System.Single||
|__NoiseVariation__|System.Single||
|__UseVertexSelection__|System.Boolean||
|__AmountDistribution__|System.Numerics.Vector3||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
