#  __MosiacTiling__
in [Lib.image.fx.stylize](lib)

___

Subdivides the incoming image into recursive tiles. 
This effect looks like the resolution of the image is reduced also known as 'pixelate' or 'resisizing without sampling'.

Check out the presets for an overview.

For similar effects or interesting combinations see: [MosaicTiling] [VoronoiCells] [SubdivisionStretch] [HoneyCombTiles] [TriangleGridTransition] [Dither] [AsciiRender]

Tags:
Pixelate / pixilated / Pixel / resolution / lowres / low-res / Pixelart / resolution / Mosiac

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__FxTextures__ (Texture2D)|Image input|
|__Center__ (Vector2)|Shifts the position of the effect over the input image|
|__Stretch__ (Vector2)|Defines the stretching (currently not evaluated)|
|__Size__ (Single)|Defines the scaling of the tiles|
|__SubdivisionThreshold__ (Single)|Defines the threshold value from which a tile is further subdivided|
|__MaxSubdivisions__ (Int32)|Defines the maximum amount subdivisions|
|__Randomize__ (Single)|Randomizes the threshold for subdivisions|
|__Padding__ (Single)|Defines the thickness of the lines between the tiles|
|__Feather__ (Single)|Defines the sharpness of the lines between the tiles|
|__GapColor__ (Vector4)|Defines the color and alpha of the lines between the tiles|
|__MixOriginal__ (Single)|Multiplies the color of the original image with the result|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
