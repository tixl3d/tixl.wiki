#  __LinePoints__
in [Lib.point.generate](lib)

___

Define points from a source position to a direction.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Count__ (Int32)|-|
|__Center__ (Vector3)|Starting point.|
|__Direction__ (Vector3)|The direction the line is being oriented. E.g. 0, 1, 0 would point the line upwards.|
|__Length__ (Single)|A factor multiplied to the direction of the line. <BR/>Direction of 2, 0, 0  × 1  and 1, 0, 0 × 2 are equavilent.|
|__Pivot__ (Single)|Defines how the Line is centered.<BR/><BR/>0 - the line starts at center<BR/>0.5 - the line is centered<BR/>1.0 -  the last point of the line is at the Center.|
|__GainAndBias__ (Vector2)|-|
|__Scale__ (Vector2)|-|
|__F1__ (Vector2)|-|
|__F2__ (Vector2)|-|
|__ColorA__ (Vector4)|Color at the start of the line (I.e. at the Center)|
|__ColorB__ (Vector4)|-|
|__Orientation__ (Int32)|Sadly there is no simple method to define the orientation of the points.<BR/><BR/>Simple: Ignores Line direction and use the Orientation and Angle<BR/>Up Vector: Orient X towards the direction. This can have unpredictable results when line is pointing up or when using Orientation Angles.|
|__Twist__ (Single)|Twist the point orientations around the direction axis. This can ue useful if the line points are used as targers for repeating other elements, e.g, to build a spiral staircase.|
|__OrientationAxis__ (Vector3)|-|
|__OrientationAngle__ (Single)|-|
|__AddSeparator__ (Boolean)|When combining multiple lines into a single buffer, check this option will prevent connecting them.|
|__W__ (Single)|Width at the beginning of the line.|
|__WOffset__ (Single)|Delta added to the the start width.|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
