#  __TransformPoints__
in [lib.point.gpu](lib)

___

Transforms incoming points.

Tips: 
- Try to activate .WIsWeight and combine this operator with [SelectPoints].
- Changing the Space to Point can be used to offset the points.




___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Points__|T3.Core.DataTypes.BufferWithViews|Required|
|__Translation__|System.Numerics.Vector3|Optional|
|__Rotation__|System.Numerics.Vector3|Optional|
|__Scale__|System.Numerics.Vector3|Optional|
|__UniformScale__|System.Single|Optional|
|__UpdateRotation__|System.Boolean|Optional|
|__ScaleW__|System.Single|Optional|
|__OffsetW__|System.Single|Optional|
|__Space__|System.Int32|Optional|
|__WIsWeight__|System.Boolean|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
