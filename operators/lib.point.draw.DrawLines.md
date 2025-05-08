#  __DrawLines__
in [Lib.point.draw](lib)

___

Draws a point buffer as lines. The lines will be aligned to the camera, but their width will shrink with distance to the camera. You can override this with the ScaleWithDistance parameter. We use the point’s W attribute as a scale factor for the line width. If the W attribute of a point is NaN (Not a Number), that point is not being drawn and acts as a separator between the adjacent line segments. This allows a point buffer to contain multiple disconnected line segments.
DrawLines ignores the orientation defined by the points. Consider using [DrawRibbons] if you need consistent orientation.

Some caveats:
---------------
Long line segments that intersect the camera plane (i.e., one point is in front of the camera and the other behind the camera) will not be rendered correctly. Please consider using [DrawRaypoints] for this.

Performance considerations:
---------------
Drawing lines is fast. Depending on your graphics card, you can draw millions of lines per frame. Performance will be impacted by the length of your lines rather than the point count. This is directly related to your render target’s resolution and multi-sampling level (MSAA).

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Input for GPoints|
|__Color__ (Vector4)|Defines the color of the Lines.<BR/>If a Texture is used this color will be multiplied.|
|__LineWidth__ (Single)|Defines the width|
|__WidthFactor__ (Int32)|-|
|__ShrinkWithDistance__ (Single)|-|
|__EnableZTest__ (Boolean)|Defines whether Lines cover themselves or are covered by or cover other 3D elements.|
|__Texture___ (Texture2D)|Texture Input.|
|__BlendMod__ (Int32)|Selects the Blendmode|
|__EnableZWrite__ (Boolean)|Defines whether Lines cover themselves or are covered by or cover other 3D elements.|
|__TransitionProgress__ (Single)|-|
|__WrapMode__ (TextureAddressMode)|Defines how the texture behaves when repeated.<BR/><BR/>Wrap: The texture repeats itself continuously<BR/>Mirror: The texture is mirrored and repeats infinitely.<BR/>Clamp: The texture is cut off at the edge<BR/>Border: Unclear<BR/>MirrOnce: The texture is mirrored once, then cut off|
|__UvScale__ (Single)|Uniformly scales the mapping of the used texture|
|__UvScaleFX__ (Int32)|-|
|__UseWForWidth__ (Single)|Defines whether the "W"-Value of the Gpoints used has an influence on the size of the rendered Points|
|__UseWAsTexCoordV__ (Boolean)|Defines whether the W value of the GPoints used is used to influence the mapping of the texture.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
