#  __Pixelate__
in [Lib.image.fx.stylize](lib)

___

TilesAmount parameter works only if Divisor = 0, if Divisor is greater than 0 it will divide the resolution of your image and try to keep the tiles close to a square shape.

[MosaicTiling] is similar, I needed a "pixel perfect" alternative that allows to define the desired X and Y resolution using integers.

Tags:
lowres / low-res / Pixelart / resolution / Mosaic / tiling / old-school / retro / grid

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Color__ (Vector4)|Multiplier color applied to the final output|
|__Divisor__ (Int32)|Sets the size of the tiles according to the source resolution|
|__TileAmount__ (Int2)|Set X and Y resolution (ignored if Divisor is greater than 0) |
|__Shape__ (Texture2D)|Customize the tile, could be used to |
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
