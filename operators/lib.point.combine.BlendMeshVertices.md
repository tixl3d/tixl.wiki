#  __BlendMeshVertices__
in [lib.point.combine](lib)

___

Blends between two sets of mesh vertices. This only yields meaningful (I.e. predicatable results) for mesh with same vertex count and topology.

___

## Outputs
|Name|Type|
|----|---|
|__BlendedMesh__|T3.Core.DataTypes.MeshBuffers|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__BlendValue__|System.Single||
|__BlendMode__|System.Int32||
|__Pairing__|System.Int32||
|__RangeWidth__|System.Single||
|__Scatter__|System.Single||
|__MeshA__|T3.Core.DataTypes.MeshBuffers|Required|
|__MeshB__|T3.Core.DataTypes.MeshBuffers|Required|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
