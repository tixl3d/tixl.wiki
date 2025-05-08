#  __DrawRibbons__
in [Lib.point.draw](lib)

___

Draws a point buffer as ribbons. The lines will distance to the camera. You can override this with the ScaleWithDistance parameter. 
We use the points W attribute as a scale factor for the line width. 
If the W attribute of a point is NaN (Not a Number), that point is not being drawn and acts as a separator between the adjacent line segments.

Also see [DrawPoints], [DrawLines] and [DrawBillboards].
For a detailed interactive Tutorial about Toolls Renderpipeline see [HowToDrawThings].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Input for Points|
|__Color__ (Vector4)|Selects the color for the ribbons.|
|__Width__ (Single)|Width of the Ribbons|
|__Spin__ (Single)|Uniformly rotates the ribbon around its center|
|__Twist__ (Single)|Rotates the end point of the Ribbon and thus twists it.|
|__TextureMode__ (Int32)|Defines the mode in which the texture is mapped to the tape. |
|__TextureRange__ (Vector2)|Modifies the Start- and Endpoint of the used texture scaling / stretching it.|
|__EnableDepthWrite__ (Boolean)|Defines whether Ribbons cover itself or is covered by or covers other 3D elements.|
|__BlendMod__ (Int32)|Selects the Blendmode.|
|__Culling__ (CullMode)|Defines the transparency of the surface.<BR/>None: All surfaces are "bothsided" or always visible from all sides<BR/>Front: The normals are flipped (frontside is transparent / backside visible)<BR/>Back: Default (Frontside is visible / backside is invisible)|
|__UseWAsWeight__ (Boolean)|Defines whether the "W" value of the points used has an influence on the width of the ribbon.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
