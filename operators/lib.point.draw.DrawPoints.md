#  __DrawPoints__
in [Lib.point.draw](lib)

___

Draws a point buffer with the set camera, transform, and fog. The points are drawn as camera-facing billboards, ignoring the point orientation. The W attribute of the points is used for scaling. This can be controlled with the UseWForSize parameter.

You can connect a texture to override the round shape.

There are many Operators allowing you to create and manipulate point buffers in countless ways. Please have a look at the examples listed below.

For additional effects, you can experiment with different blend modes or disable depth testing. Note, however, that the points are drawn in the order they are defined in the buffer and not sorted by distance to the camera. This can introduce unwanted artifacts with transparent blending.

Although drawing points is fast, drawing very large points can lead to high fill rates and can drastically impact render performance.

Some notes regarding the size: For historic reasons we apply a 1/10 factor on the size: A point with W=1 will have a radius of 0.01 world units. So a scale of 5 draws a point with a 1 unit diameter.


Also see: [HowToDrawThings], [HowToUsePoints], [DrawLines], [DrawRibbons].
For an Operator with more Options see [DrawBillboards].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Input for Points|
|__PointSize__ (Single)|Defines the size of the Points|
|__ScaleFactor__ (Int32)|-|
|__UsePointsScale__ (Boolean)|-|
|__Color__ (Vector4)|Defines the color of the Points.<BR/>If a Texture is used this color will be multiplied.|
|__BlendMode__ (Int32)|Defines the Blendmode.|
|__AlphaCutOff__ (Single)|-|
|__FadeNearest__ (Single)|Points closer to the camera fade out.|
|__EnableZWrite__ (Boolean)|Defines whether points cover themselves or are covered by or cover other 3D elements.|
|__EnableZTest__ (Boolean)|Defines whether points cover themselves or are covered by or cover other 3D elements.|
|__Texture___ (Texture2D)|Input for a texture map|
|__ColorField__ (ShaderGraphNode)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
