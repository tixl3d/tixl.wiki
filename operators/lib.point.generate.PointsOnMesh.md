#  __PointsOnMesh__
in [lib.point.generate](lib)

___

Get evenly distributed points on mesh. Note that the initial evaluation of the Mesh is extremely slow and should not be done on every frame.

___

## Outputs
|Name|Type|
|----|---|
|__ResultPoints__|T3.Core.DataTypes.BufferWithViews|
|__Colors__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Seed__|System.Single||
|__Count__|System.Int32||
|__Mesh__|T3.Core.DataTypes.MeshBuffers|Required|
|__IsEnabled__|System.Boolean||
|__Texture__|SharpDX.Direct3D11.Texture2D||
|__UseVertexSelection__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
