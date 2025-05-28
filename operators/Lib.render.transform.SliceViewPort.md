#  __SliceViewPort__
in [Lib.render.transform](lib)

___

Modifies the Viewport and projection matrix to help drawing grid cells. 

In the simplest form this can be used to limit the rendering to a letter box format (I.e. with black bars on top and bottom).
In a more complex setup it can be combined with Loop to draw a grid of render passes. See example for more details.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubGraph__ (CommandRequired)|-|
|__CellIndex__ (Int32Required)|-|
|__CellCounts__ (Int2)|-|
|__Stretch__ (Vector2)|-|
|__Mode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
|__Count__|System.Int32|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
