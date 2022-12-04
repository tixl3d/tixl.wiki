#  __DrawPoints__
in [lib.point.draw](lib)

___

Draws a point buffer with the set camera, transform and fog. The points are drawn as camera-facing billboards, ignoring the point orientation. The W attribute of the points is used for scaling. This can be controlled with the UseWForSize parameter.

You can connect a texture to override the round shape.

There are many Operators allowing you to create and manipulate point buffers in countless ways. Please have a look at the examples listed below.

For additional effects you can experiment with different blend modes or disable depth testing. Note however that the points are drawn in the order they are defined in the buffer and not sorted by distance to camera. This can introduce unwanted artifacts with transparent blending.

Although drawing points is fast, drawing very large points can lead to high fill rates and can drastically impact render performance.

Also see: [HowToDrawThings], [HowToUsePoints]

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
|__Texture___|SharpDX.Direct3D11.Texture2D||
|__EnableZWrite__|System.Boolean||
|__EnableZTest__|System.Boolean||
|__BlendMode__|System.Int32||
|__FadeNearest__|System.Single||
|__UseWForSize__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
