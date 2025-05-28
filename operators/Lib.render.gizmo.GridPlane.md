#  __GridPlane__
in [Lib.render.gizmo](lib)

___

A helper gizmo that can uses a fragment shader to draw smooth grid lines.

This is what is visible in the viewport when "show gizmo and floor grid" is activated in an output window.

Also known as: Floor Grid, grid, coordinate system, graticule, 

If you want to apply Fog consider using [DrawLineGrid] which uses line geometry.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Color__ (Vector4)|Defines the color of the grid|
|__Size__ (Single)|Defines how far the grid extends into the distance|
|__Scale__ (Single)|Defines the distance between the lines in the grid|
|__Rotation__ (Vector3)|Rotates the grid around its own axis<BR/><BR/>Notice: The shader does not currently support all orientations and produces unpredictable results at some angles|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
