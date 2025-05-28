#  __NGonGradient__
in [Lib.image.generate.basic](lib)

___

Renders a polygon shape similar to [NGon], [Blob] or [RoundedRect].

Similar Ops: [Rings] [RadialGradient] [LinearGradient]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Position__ (Vector2)|X/Y position, in relative units.|
|__Sides__ (Single)|Defines the amount of sides|
|__Radius__ (Single)|Defines the radius|
|__Curvature__ (Single)|Defines if the outer line is convex or concave and can also invert the shape|
|__Roundness__ (Single)|Defines how round / sharp the corners are|
|__Blades__ (Single)|Offsets every second edge to create sharp corners|
|__Rotate__ (Single)|Rotates the object around its center|
|__Gradient__ (Gradient)|Defines the Gradient|
|__Width__ (Single)|Defines the size of the gradient|
|__Offset__ (Single)|Offsets the gradient inward / outward|
|__PingPong__ (Boolean)|Mirrors the gradient inward|
|__Repeat__ (Boolean)|Repeats the Gradient outward|
|__BiasAndGain__ (Vector2)|Bias and gain to control the gradient|
|__BlendMode__ (Int32)|Blend mode between the generated blob graphic and the backgrund image, if one is provided.|
|__Resolution__ (Int2)|Output resolution in pixels. Set to 0 for dynamic resolution.|
|__Image__ (Texture2D)|An optional background image. If connected allows to apply different BlendingModes.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
