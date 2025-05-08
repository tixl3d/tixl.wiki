#  __PointTrail__
in [Lib.point.generate](lib)

___

Keeps previous copies of points in a cycling buffer that can be used to draw trails and other effects.
Hint: If some features don't work as expected try [PointTrail2]

Can be used with [DrawPoints] [DrawLines] [DrawBillboards] and similar

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Point input|
|__TrailLength__ (Int32)|Defines the length of the trail by the amount of points added|
|__IsEnabled__ (Boolean)|Enables / disables the trail|
|__Reset__ (Boolean)|Resets the trail when clicked|
|__AddSeperatorThreshold__ (Single)|Defines the threshold for the seperator|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
