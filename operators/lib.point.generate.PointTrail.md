#  __PointTrail__
in [Lib.point.generate](lib)

___

Same as [PointTrail] with added internal features for [DrawBillboards]
Keeps previous copies of points in a cycling buffer that can be used to draw trails and other effects.

Can be used with [DrawPoints] [DrawLines] [DrawBillboards] and similar

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Point input|
|__TrailLength__ (Int32)|Defines the length of the trail by the amount of points added|
|__WriteTrailOrderTo__ (Int32)|-|
|__IsEnabled__ (Boolean)|Enables / disables the trail|
|__Reset__ (Boolean)|Resets the trail when clicked|
|__WriteLineSeparators__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
