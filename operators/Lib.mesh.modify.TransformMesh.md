#  __TransformMesh__
in [Lib.mesh.modify](lib)

___

Generates a new set of transformed vertices for a mesh.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Mesh__ (MeshBuffersRequired)|-|
|__Translation__ (Vector3)|Moves the incoming mesh<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)<BR/>|
|__Rotation__ (Vector3)|Rotates the incoming mesh around the following axes:<BR/><BR/>X: Horizontal axis<BR/>Y: Vertical axis<BR/>Z: Forward axis<BR/>|
|__Scale__ (Vector3)|Scales the incoming subgraph in the following directions:<BR/><BR/>X: Width<BR/>Y: Height<BR/>Z: Depth<BR/>|
|__UniformScale__ (Single)|Uniformly scales the incoming mesh|
|__UseVertexSelection__ (Boolean)|Defines whether only selected vertices should be affected by the manipulation|
|__Pivot__ (Vector3)|Moves the Pivot (center point) of the incoming subgraph:<BR/><BR/>X (-left / +right) <BR/>Y (-down / + up) <BR/>Z (-forward/+backwards)<BR/><BR/>The Pivot Point determines the location of the incoming subgraph Gizmo. Transforming its location can make it easier to perform transformations around the position you want.<BR/>|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
