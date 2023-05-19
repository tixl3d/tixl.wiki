#  __TransformPoints__
in [lib.point.transform](lib)

___

Transforms incoming points.

Tips: 
- Try to activate .WIsWeight and combine this operator with [SelectPoints].
- Changing the Space to Point can be used to offset the points.




___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Translation__|System.Numerics.Vector3||
|__Rotation__|System.Numerics.Vector3||
|__Stretch__|System.Numerics.Vector3||
|__Scale__|System.Single||
|__UpdateRotation__|System.Boolean||
|__Shearing__|System.Numerics.Vector3||
|__ScaleW__|System.Single||
|__OffsetW__|System.Single||
|__Space__|System.Int32||
|__WIsWeight__|System.Boolean||
|__Points__|T3.Core.DataTypes.BufferWithViews|Required|
|__Pivot__|System.Numerics.Vector3||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
