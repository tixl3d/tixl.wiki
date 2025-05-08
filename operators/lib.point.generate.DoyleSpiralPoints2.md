#  __DoyleSpiralPoints2__
in [Lib.point.generate](lib)

___

Generate a set of points that with decreasing to sizes that can be used to draw a Doyle spiral:

In the mathematics of circle packing, a Doyle spiral is a pattern of non-crossing circles in the plane in which each circle is surrounded by a ring of six tangent circles. 
These patterns contain spiral arms formed by circles linked through opposite points of tangency, with their centers on logarithmic spirals of three different shapes. 

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Steps__ (Int32)|Amount of points along the spiral|
|__Offset__ (Single)|Offsets the position of the drawn points on the spiral|
|__PointsPerStep__ (Int32)|Defines of how many points one step consists of|
|__SpiralSteepness__ (Int32)|Defines how intense the size of the points increases with each row|
|__Scale__ (Single)|Uniformly scales the size|
|__ScaleBias__ (Single)|Non-uniformly scales the position of the points on the spiral<BR/>The points in the center get compressed while the outer points get pushed outwards|
|__CenterPositionScale__ (Single)|Scales the center of the spiral cutting off all affected points|
|__W__ (Single)|Scales the W-Value of the points (default = size of the points)|
|__WBias__ (Single)|Defines how intense the outer points grow in size|
|__CenterSizeScale__ (Single)|Scales the inner points of the spiral cutting pff points by reducing their size|
|__Center__ (Vector3)|Transforms the center / pivot of the spiral|
|__OrientationAxis__ (Vector3)|-|
|__OrientationAngle__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
