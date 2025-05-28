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
|__Mode__ (Int32)|-|
|__GridScale__ (Single)|-|
|__GridStretch__ (Vector3)|-|
|__Offset__ (Vector3)|-|
|__Scatter__ (Single)|-|
|__BiasAndGain__ (Vector2)|-|
|__UseWAsWeight__ (Boolean)|-|
|__UseSelection__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
