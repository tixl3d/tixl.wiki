#  __RoundedRect__
in [Lib.image.generate.basic](lib)

___

Generates a rounded rectangle.

Can be customised to create a variety of shapes, similarly to [Blob].

AKA: rectangle, square, ellipse, circle, rings, blob, vignette

Tips:

Similar Ops: [NGon] [RoundedRect] [Rings] [RadialGradient] [LinearGradient] [Blob]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|Image to use as a background for the shape.<BR/>Drawn behind the background color.|
|__Color__ (Vector4)|Fill color of the shape.|
|__Background__ (Vector4)|Background color of the shape.|
|__Position__ (Vector2)|Center position.|
|__Stretch__ (Vector2)|Stretches the shape non-uniformly.|
|__Scale__ (Single)|Scales the shape uniformly.|
|__Rotate__ (Single)|Rotates the shape.|
|__Round__ (Single)|Rounds corners of the shape.<BR/>A value of 0 will create sharp corners, and 1 will create a pill shape.|
|__StrokeColor__ (Vector4)|Color used by the shape stroke.|
|__Stroke__ (Single)|Stroke (outline) thickness.|
|__Feather__ (Single)|Feather edges to reduce pixel artifacts.<BR/>Can also be used to blur the shape.<BR/>Set to a negative value to create a vignette.|
|__FeatherBias__ (Single)|Weights the feathering towards one edge or the other of the blurred region.|
|__Resolution__ (Int2)|Output resolution in pixels. Set to 0 for dynamic resolution.|
|__GenerateMips__ (Boolean)|Generate mipmaps (scaled-down versions of this image for use in situations where many small copies are shown on screen.)<BR/>Will increase memory usage.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
