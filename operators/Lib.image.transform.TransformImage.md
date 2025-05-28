#  __TransformImage__
in [Lib.image.transform](lib)

___

Rotates, offsets, and scales the incoming image.
It includes texture wrapping modes: Repeat, Mirror, Clamp, Border...
It's a powerful and versatile operator with many use cases such as tiling textures, patterns, decals...

To control how the image changes when it's repeating use: [MirrorRepeat]
A more sophisticated version: [KochKaleidoskope]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Offset__ (Vector2)|Moves the incoming image|
|__Stretch__ (Vector2)|Scales the incoming image in the following directions:<BR/><BR/>X: Width<BR/>Y: Height|
|__Scale__ (Single)|Linearly scales the incoming image|
|__Rotation__ (Single)|Rotates the incoming image|
|__Resolution__ (Int2)|Overwrites the resolution of the incoming image|
|__ResolutionFactor__ (Vector2)|This can be useful to scale down and |
|__GenerateMips__ (Boolean)|Defines whether Mipmaps should be generated|
|__Filter__ (Filter)|Defines the Image filtering used|
|__WrapMode__ (Int32)|Defines how the area around the image is will be rendered|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
