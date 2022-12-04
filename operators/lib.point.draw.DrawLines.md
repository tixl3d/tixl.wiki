#  __DrawLines__
in [lib.point.draw](lib)

___

Draws the a point buffer as lines. The lines will be aligned to the camera, but their width will shrink with distance to the camera. You can override this with the ScaleWithDistance parameter. We use the point’s W attribute as a scale factor for the line width. If the W attribute of a point is NaN (Not a Number) that point is not being drawn and acts as a separator between the adjacent line segments. This allow a point buffer to contain multiple disconnected line segments.
DrawLines ignores the orientation defined by the points. Consider using [DrawRibbons] if you need consistent orientation.

Some caveats
---------------
Long line segments that intersect the camera plane (I.e. one point is in front of the camera and the other behind the camera) will not be rendered correctly. Please consider using [DrawRaypoints] for this.

Performance considerations
---------------
Drawing lines is fast. Depending on your graphics card, you can draw millions of lines per frame. Performance will by impacted by the length of your lines rather than point count. This is directly related to your render target’s resolution and multi-sampling level (MSAA).


___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Color__|System.Numerics.Vector4||
|__Size__|System.Single||
|__ShrinkWithDistance__|System.Single||
|__TransitionProgress__|System.Single||
|__UseWForWidth__|System.Single||
|__UseWAsTexCoordV__|System.Boolean||
|__Texture___|SharpDX.Direct3D11.Texture2D||
|__EnableTest__|System.Boolean||
|__EnableDepthWrite__|System.Boolean||
|__BlendMod__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
