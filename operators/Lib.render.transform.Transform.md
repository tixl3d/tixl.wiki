#  __Transform__
in [Lib.render.transform](lib)

___

Moves, Scales and Rotates the sub graph. 
Transform ops can be chained to add local pivots.

Also see [HowToDraw3d] playground.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|-|
|__Translation__ (Vector3)|Moves the incoming subgraph<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)<BR/>|
|__Rotation__ (Vector3)|Rotates the incoming subgraph around the following axes:<BR/><BR/>X: Horizontal axis<BR/>Y: Vertical axis<BR/>Z: Forward axis<BR/>|
|__Scale__ (Vector3)|Scales the incoming subgraph in the following directions:<BR/><BR/>X: Width<BR/>Y: Height<BR/>Z: Depth<BR/>|
|__UniformScale__ (Single)|Uniformly scales the incoming subgraph|
|__Pivot__ (Vector3)|Moves the Pivot (center point) of the incoming subgraph:<BR/><BR/>X (-left / +right) <BR/>Y (-down / + up) <BR/>Z (-forward/+backwards)<BR/><BR/>The Pivot Point determines the location of the incoming subgraph Gizmo. Transforming its location can make it easier to perform transformations around the position you want.<BR/>|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
