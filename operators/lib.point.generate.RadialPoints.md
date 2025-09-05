#  __RadialPoints__
in [Lib.point.generate](lib)

___

A versatile generator of circular point sets that can create a variety of circles, spirals, helixes, etc.

Try the presets to get an overview.

Needs a [DrawPoints], [DrawLines] or [DrawMeshAtPoints] or similar in order to become visible.

Similar: [GridPoints], [SpherePoints], [PointsOnMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Count__ (Int32)|Amount of points generated between the first and last point|
|__Radius__ (Single)|Radius of radial|
|__OffsetRadius__ (Single)|This value defines how far the radius of the last point deviates from the radius of the first point.<BR/><BR/>Especially helpful if Cycles are increased|
|__Center__ (Vector3)|Moves the points:<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward / +backwards)|
|__Axis__ (Vector3)|-|
|__OffsetCenter__ (Vector3)|Moves the position of the last point in relation to the first point:<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up),<BR/>Z (-forward / +backward)<BR/>|
|__StartAngle__ (Single)|-|
|__Rotations__ (Single)|-|
|__GainAndBias__ (Vector2)|-|
|__CloseCircleLine__ (Boolean)|When drawing the radial points as a closed line, two additional points have to be appended: One at the start position and one as separator.<BR/><BR/>It will add an overlapping point and a separator, so the number of corners will be Count - 2.|
|__Scale__ (Vector2)|The first value will be default uniform scale factor. <BR/>The y component is and offset to that at the end of the point.|
|__F1__ (Vector2)|The first value will be default Fx1 value. <BR/>The y component is and offset to that at the end of the point.|
|__F2__ (Vector2)|The first value will be default Fx2 value. <BR/>The y component is and offset to that at the end of the point.|
|__Color__ (Vector4)|-|
|__OrientationAxis__ (Vector3)|-|
|__OrientationAngle__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
