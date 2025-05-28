#  __SampleCurve__
in [Lib.numbers.curve](lib)

___

Creates a window in the 'graph' in which a curve editor with a single curve is created. 

This curve can be edited (in the 'Parameters' view) in the same way as the animation curves in the standard timeline.

Functions:

- Left mouse click: Select points
- Left-click and drag: Move points and their Bezier points
- Left-click + alt: Create new point on the curve
- Right-click: Options (extra and interpolation etc.)
- Right-click dragging: Panning the view inside the curve editor
- Clicking the Icon in the upper left corner opens the curve in a bigger window

ProTip: If the 'result' from an [AnimValue] is connected to the U-Input, you get an easily editable automatically animated curve with many options

Info: Selecting and moving this operator in the graph can sometimes be difficult. To the left of the CurveEditor there is a surface (with anti-slip coating ;) ) that is best suited for selecting and moving the operator.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Curve__ (Curve)|Curve Input / Editor|
|__U__ (SingleRelevant)|Input for controlling the horizontal axis|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|
|__CurveOutput__|T3.Core.DataTypes.Curve|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
