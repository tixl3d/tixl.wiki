#  __NGon__
in [Lib.image.generate.basic](lib)

___

Renders a polygon shape similar to [Blob] or [RoundedRect].

Similar Ops: [NGon] [RoundedRect] [Rings] [RadialGradient] [LinearGradient] [Blob]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__Fill__ (Vector4)|-|
|__Background__ (Vector4)|-|
|__Sides__ (Single)|Defines the amount of sides|
|__Radius__ (Single)|Defines the radius|
|__Curvature__ (Single)|Defines if the outer line is convex or concave and can also invert the shape|
|__Blades__ (Single)|Offsets every second edge to create sharp corners|
|__Feather__ (Single)|Defines how sharp the outer edge of the object is rendered|
|__Round__ (Single)|Smoothes the whole shape|
|__FeatherBias__ (Single)|Defines the bias for the Feather|
|__Position__ (Vector2)|X/Y position, in relative units.|
|__Rotate__ (Single)|Rotates the object around its center|
|__Resolution__ (Int2)|Output resolution in pixels. Set to 0 for dynamic resolution.|
|__BlendMode__ (Int32)|Blend mode between the generated blob graphic and the backgrund image, if one is provided.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
