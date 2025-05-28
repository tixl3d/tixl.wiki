#  __Raster__
in [Lib.image.generate.pattern](lib)

___

Generates a wide range of patterns of dots and lines.

Connecting a texture to the Image input will allow the pattern to be influenced differently at different parts of the texture.

AKA: polkadot, pattern, grid, crosshair


Other interesting patterns can be generated with [SinForm] [ZollnerPattern] [FraserGrid] [Raster] [CheckerBoard] [RyojiPattern2] [RyojiPattern1]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|Adds an image to the background.<BR/>This image can also be used to control other parameters dynamically.|
|__Offset__ (Vector2)|Offsets the position of the raster texture.<BR/>An offset of 1 is equivalent to the distance between dots.|
|__Rotate__ (Single)|Rotates the pattern. Measured in degrees.|
|__Stretch__ (Vector2)|Stretches the pattern unevenly.|
|__Scale__ (Single)|Scales the pattern evenly.|
|__Color__ (Vector4)|Main color of the raster pattern, used by dots and lines.|
|__Background__ (Vector4)|Color of the background behind the raster pattern.|
|__MixOriginal__ (Single)|Blends the image in with the background color.<BR/>Note that the image will only be visible if the background color has transparency.|
|__Resolution__ (Int2)|Output resolution. Set to 0 for dynamic scaling.|
|__DotSize__ (Single)|Size of the dots in the pattern.|
|__LineWidth__ (Single)|Width of the lines in the pattern.|
|__LineRatio__ (Single)|At values below 0.5, creates a gap in the middle of the lines.<BR/>At values above 0.5, creates a gap where lines intersect.<BR/><BR/>Uses a circular crop to create these gaps, so high line widths with a low ratio will cause the lines to look like circles.|
|__Feather__ (Single)|Feathers (blurs) the raster pattern. Useful for smoothing out pixelated edges.<BR/>Affected by the background color, even when it's transparent!|
|__RedToDotSize__ (Single)|Strength of the input texture's red color channel on the dot size.<BR/>Requires a texture to be connected to the Image input.|
|__GreenToLineWidth__ (Single)|Strength of the input texture's green color channel on the line width.<BR/>Requires a texture to be connected to the Image input.|
|__BlueToLineRatio__ (Single)|Strength of the input texture's blue color channel on the line ratio.<BR/>Requires a texture to be connected to the Image input.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
