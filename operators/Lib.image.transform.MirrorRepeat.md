#  __MirrorRepeat__
in [Lib.image.transform](lib)

___

Shifts, slices or mirrors the incoming image to create endless textures or kaleidoscopic patterns when combined with itself

A more sophisticated version: [KochKaleidoskope]
For simpler transformations: [TransformImage]

Similar effects or interesting combinations: [MosaicTiling] [VoronoiCells] [SubdivisionStretch]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|Image input|
|__RotateMirror__ (Single)|Rotates the result|
|__RotateImage__ (Single)|Rotates the incoming image before its mirrored|
|__Width__ (Single)|Defines the distance between the mirrors. A smaller distance many mirrored stripes.|
|__Offset__ (Single)|Offsets the result along the mirror axis|
|__OffsetEdge__ (Single)|-|
|__Offsetimage__ (Vector2)|Offsets the image before it is mirrored|
|__ShadeAmount__ (Single)|Darkens one side of the mirrored image<BR/><BR/>Hint: If combined with a small width it creates a 'Fanfold' effect|
|__ShadeColor__ (Vector4)|Defines the color that is used for shading|
|__Resolution__ (Int2)|Defines the resolution of the result in pixels|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
