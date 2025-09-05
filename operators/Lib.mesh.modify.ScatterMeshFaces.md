#  __ScatterMeshFaces__
in [Lib.mesh.modify](lib)

___

This op is similar to [DisplaceMesh]. However, it uses face centers instead of the vertices to "scatter" a mesh while keeping the size of the individual faces.

Please note that this effect works best with flat shader meshes created by [SplitMeshVertices], because this operator will generate artifacts for meshes that use shared vertices.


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

⚠ Everything else is automatically generated and will be overwritten regularly.
