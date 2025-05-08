#  __TransformPoints__
in [Lib.point.transform](lib)

___

Transforms incoming points.

Tips:
- Try to activate .WIsWeight and combine this operator with [SelectPoints].
- Changing the Space to Point can be used to offset the points.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Space__ (Int32)|Defines the space|
|__Translation__ (Vector3)|Moves the incoming points<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)<BR/>|
|__Rotation__ (Vector3)|Rotates the incoming subgraph around the following axes:<BR/><BR/>X: Horizontal axis<BR/>Y: Vertical axis<BR/>Z: Forward axis<BR/>|
|__Stretch__ (Vector3)|Scales the incoming subgraph in the following directions:<BR/><BR/>X: Width<BR/>Y: Height<BR/>Z: Depth<BR/>|
|__Scale__ (Single)|Uniformly scales the incoming subgraph|
|__UpdateRotation__ (Boolean)|Defines if the rotation of the points is ignored|
|__Shearing__ (Vector3)|Shears the incoming points<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)<BR/>|
|__Pivot__ (Vector3)|Moves the Pivot (center point) of the incoming subgraph:<BR/><BR/>X (-left / +right) <BR/>Y (-down / + up) <BR/>Z (-forward/+backwards)<BR/><BR/>The Pivot Point determines the location of the incoming subgraph Gizmo. Transforming its location can make it easier to perform transformations around the position you want.<BR/>|
|__Strength__ (Single)|-|
|__StrengthFactor__ (Int32)|-|
|__ScaleW__ (Single)|Scales the W of the incoming points|
|__OffsetW__ (Single)|Defines the value that is added / subtracted from W|
|__WIsWeight__ (Boolean)|Defines if points with different Ws are treated differently|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
