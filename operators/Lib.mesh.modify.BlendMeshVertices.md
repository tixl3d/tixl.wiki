#  __BlendMeshVertices__
in [Lib.mesh.modify](lib)

___

Blends between two sets of mesh vertices. This only yields meaningful (i.e., predictable results) for meshes with the same vertex count and topology.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__MeshA__ (MeshBuffersRequired)|Input for Mesh A|
|__MeshB__ (MeshBuffersRequired)|Input for Mesh A|
|__BlendValue__ (Single)|Defines the transition between the two meshes<BR/>0 = Mesh A is displayed without changes<BR/>1 = Mesh B is displayed without changes<BR/>If the 'BlendMode' ist set to 'Blend', the vertices overshoot at values lower than 0 and higher than 1.<BR/>If the 'Blendmode' is set to 'RangeBlendSmooth', the transition loops.|
|__Scatter__ (Single)|Adds a random noise to the vertices position during the transition|
|__BlendMode__ (Int32)|Defines how to blend between the meshes|
|__RangeWidth__ (Single)|Defines the Range width when the 'BlendMode' is set to 'RangeBlend' or 'RangeBlendSmooth'|
|__Pairing__ (Int32)|Selects the mode with which vertices are paired for blending|
## Outputs
|Name|Type|
|----|---|
|__BlendedMesh__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
