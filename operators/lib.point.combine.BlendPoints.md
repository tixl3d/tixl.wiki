#  __BlendPoints__
in [Lib.point.combine](lib)

___

Creates different transitions between two different point setups

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__PointsA___ (BufferWithViewsRequired)|Input for Point Setup A|
|__PointsB___ (BufferWithViewsRequired)|Input for Point Setup B|
|__BlendFactor__ (Single)|Defines the transition between the two point setups<BR/>0 = PointsA is displayed without changes<BR/>1 = PointsB is displayed without changes<BR/>If the 'BlendMode' is set to 'Blend', the points overshoot at values lower than 0 and higher than 1.<BR/>If the 'BlendMode' is set to 'RangeBlendSmooth', the transition loops.|
|__Scatter__ (Single)|Adds random noise to the points' position during the transition|
|__BlendMode__ (Int32)|Defines how to blend between the point setups|
|__RangeWidth__ (Single)|Defines the range width when the 'BlendMode' is set to 'RangeBlend' or 'RangeBlendSmooth'|
|__Pairing__ (Int32)|Selects the mode with which points are paired for blending|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
