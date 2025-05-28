#  __DisplaceMesh__
in [Lib.mesh.modify](lib)

___

Distorts the input mesh by displacing its vertices by an amount controlled by the connected input texture. 

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputMesh__ (MeshBuffersRequired)|-|
|__Mode__ (Int32)|-|
|__Amount__ (Single)|-|
|__AmountDistribution__ (Vector3)|Applies a channel weight to the axis.|
|__Offset__ (Vector3)|Additional offsets to the displacement without applying the displacement map.|
|__Texture__ (Texture2DRequired)|The displacement texture. Depending the color channels will be applied as average or individually.<BR/>The alpha is always applied as factor.|
|__ScaleUV__ (Vector2)|Scales the displacement map.|
|__UseVertexSelection__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
