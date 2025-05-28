#  __HoneyCombTiles__
in [Lib.image.fx.stylize](lib)

___

Creates a hexagonal pattern based on an incoming image.
Tip: Use [AdjustColors] on the incoming image to manipulate the pattern

For similar effects or interesting combinations see: [MosaicTiling] [VoronoiCells] [SubdivisionStretch] [HoneyCombTiles] [TriangleGridTransition] [Dither] [AsciiRender]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Fill__ (Vector4)|-|
|__Background__ (Vector4)|-|
|__Center__ (Vector2)|Shifts the position of the Tiles without affecting the incoming image|
|__Rotation__ (Single)|Rotates the pattern without rotating the incoming image|
|__Divisions__ (Single)|Defines the size of the Tiles|
|__LineThickness__ (Single)|Defines the thickness of the lines between the Tiles|
|__MixOriginal__ (Single)|Defines if and how much the incoming image is multiplied with the generated pattern|
|__Resolution__ (Int2)|Overwrites the resolution|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
