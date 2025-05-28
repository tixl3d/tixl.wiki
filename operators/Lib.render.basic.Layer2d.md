#  __Layer2d__
in [Lib.render.basic](lib)

___

Creates a 2D plane in 3D space onto which the incoming image is rendered.
This op automatically adjusts to the correct aspect ratio.

A possible alternative [QuadMesh] -> [DrawMesh] -> [SetMaterial] in combination with [RenderTarget].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2DRequired)|Texture Input for any 2D Op.<BR/>e.g. [RenderTarget], [Loadimage] etc.|
|__Position__ (Vector2)|The horizontal and vertical position of the layer in world space. \nWith the default camera the viewport at that distance is precisely two units high. So setting y to 1 will align the lower layer border to the screen center.|
|__PositionZ__ (Single)|Distance to the viewport.<BR/>Positive values reduce the distance. Negative values increase it.|
|__Rotate__ (Single)|Positive values turn the plane counterclockwise, negative values turn it clockwise.|
|__Stretch__ (Vector2)|Non-Uniform scaling of the plane.<BR/>X = Width<BR/>Y = Height|
|__Scale__ (Single)|Uniformly scales the Plane.|
|__ScaleMode__ (Int32)|Selects the mode in which the Plane should dynamically adapt to the aspect ratio of the viewport.|
|__Color__ (Vector4)|Selects a color which will be multiplied with the incoming image.|
|__BlendMode__ (Int32)|Selects the Blendmode.|
|__EnableDepthTest__ (Boolean)|This defines whether the mesh / plane covers itself or is covered by or covers other meshes.|
|__EnableDepthWrite__ (Boolean)|This defines whether the mesh / plane covers itself or is covered by or covers other meshes.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
