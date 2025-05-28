#  __Dither__
in [Lib.image.fx.stylize](lib)

___

Applies Floyd-Steinberg dithering to an image to convert it to black and white colors.

For similar effects or interesting combinations see: [MosaicTiling] [VoronoiCells] [SubdivisionStretch] [HoneyCombTiles] [TriangleGridTransition] [Dither] [AsciiRender]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__ShadowColor__ (Vector4)|Color selection for all dark pixels.|
|__HighlightColor__ (Vector4)|Color selection for all bright pixels.|
|__Method__ (Int32)|Setting is currently ignored.|
|__GrayScaleWeights__ (Vector4)|Defines which color channels are used to determine the light-dark distinction.<BR/>|
|__GainAndBias__ (Vector2)|-|
|__Scale__ (Single)|Uniformly scales the size of the effect.|
|__Offset__ (Vector2)|-|
|__BlendMethod__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
