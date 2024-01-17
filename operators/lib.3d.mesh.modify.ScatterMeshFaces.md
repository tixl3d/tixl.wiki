#  __ScatterMeshFaces__
in [lib.3d.mesh.modify](lib)

___

This op is similar to [DisplaceMesh]. However, it uses faces centers instead of the vertices to "scatter" a mesh while keeping the size of the individual faces.

Please note that this effects works best with flat shader meshes created by [SplitMeshVertices], because this operator will generate artifacts for Meshes that use shared vertices.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputMesh__ (MeshBuffers)|-|
|__Direction__ (Int32)|-|
|__Amount__ (Single)|-|
|__Rotate__ (Single)|-|
|__Push__ (Single)|-|
|__Shrink__ (Single)|-|
|__Scatter__ (Single)|-|
|__Distort__ (Single)|-|
|__NoiseAmount__ (Single)|-|
|__NoiseFrequency__ (Single)|-|
|__NoisePhase__ (Single)|-|
|__NoiseVariation__ (Single)|-|
|__UseVertexSelection__ (Boolean)|-|
|__AmountDistribution__ (Vector3)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
