#  __VisualizePoints__
in [Lib.point.draw](lib)

___

This helper operator visualizes points and their orientation. It is permanently visible, but you can toggle the default settings for these gizmos using the "Gizmo" toggle in the output window.

Understanding the size, order, and orientation of points in space can be crucial for content creation.

Depending on the use case, this operator can help you visualize:

   The centers
   The "w" attribute (represented by the scale of the center points)
   The "w" attribute (listed as the connected table on the left)
   The orientation with its axes: x (right), y (up), z (forward)
   The orientation as sprites (indicated with an "F")
   The velocity of the points encoded in the rotation (relevant only for Simulation operators).

Also, please take a look at the presets.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Visibility__ (GizmoVisibility)|-|
|__ShowCenterPoints__ (Boolean)|-|
|__ShowAxis__ (Boolean)|-|
|__ShowIndices__ (Boolean)|-|
|__Size__ (Single)|-|
|__LineThickness__ (Single)|-|
|__Color__ (Vector4)|-|
|__PointSize__ (Single)|-|
|__UseWForSize__ (Boolean)|-|
|__ShowAttributeList__ (Boolean)|-|
|__StartIndex__ (Int32)|-|
|__ShowVelocity__ (Boolean)|-|
|__ShowSpritePlane__ (Boolean)|-|
|__SpriteSize__ (Single)|-|
|__ShowXyRadius__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
