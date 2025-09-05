#  __SnapPointsToGrid__
in [Lib.point.transform](lib)

___

Rounds (floors) the position of points onto a grid, i.e., snaps them to the position of a grid.

This can be useful to debug compute shader effects that rely on a spatial grid.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Amount__ (Single)|-|
|__AmountFactor__ (Int32)|-|
|__Mode__ (Int32)|-|
|__GridScale__ (Single)|-|
|__GridStretch__ (Vector3)|-|
|__Offset__ (Vector3)|-|
|__Scatter__ (Single)|-|
|__BiasAndGain__ (Vector2)|-|
|__UseWAsWeight__ (Boolean)|This is parameter has been deprecated and is only here for reference.|
|__UseSelection__ (Boolean)|This is parameter has been deprecated and is only here for reference.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
