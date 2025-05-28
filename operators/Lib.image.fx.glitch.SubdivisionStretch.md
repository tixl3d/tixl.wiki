#  __SubdivisionStretch__
in [Lib.image.fx.glitch](lib)

___

A powerful image generation effect that splits an image into smaller and smaller fragments. The splits occur horizontal or vertical within the giving split range.

This effect is especially nice, because it can be animated either with the RandomPhase parameter or with the ScrollOffset. Combining it with an incoming image is also great, because it can produce great glitch effects.

It's similar to [RyojiPattern] and [RyojiPattern2] but produces more random results. Check out the presets and parameter documentation.


For similar effects or interesting combinations see: [MosaicTiling] [VoronoiCells] [SubdivisionStretch] [HoneyCombTiles] [TriangleGridTransition] [Dither] [AsciiRender]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|A source image from which each cell samples its color.|
|__MaxSubdivisions__ (Int32)|The maximum number of splits applied to the image. |
|__Threshold__ (Single)|The chance that the cell is no longer sub-divided. If 0, every cell will be subdivided until MaxSubdivisions is reached.|
|__UseAspectForSplit__ (Boolean)|If enabled, split direction will select the longer side. This will preven cells for becoming to stretched.|
|__SplitCenter__ (Single)|The position where a cell is split (0.5 is center).<BR/>|
|__SplitCenterVariation__ (Single)|A random amount added to the split position. This will be animated with the RandomPhase parameter.|
|__DirectionBias__ (Single)|Skews the chance of the split direction to vertical (negative) or horizontal (positive) splits.|
|__ScrollOffset__ (Vector2)|Add a scroll offset to every cell. This can be nicely combined with [AudioReaction] in AccumulativeSum mode.|
|__ScrollGainAndBias__ (Vector2)|Controls the distribution of scroll speeds of each cell.|
|__RandomPhase__ (Single)|Nicely animates the split position within the given SplitCenterVariation range.|
|__RandomSeed__ (Int32)|An additiona random seed.|
|__GapWidth__ (Single)|Inserts a gap between cells.|
|__Feather__ (Single)|Controls the sharpness of the gap. Negative numbers will invert the gap direction.|
|__GapColor__ (Vector4)|Color of the gap.|
|__GradientMode__ (Int32)|Controls how the colors are picked from the gradient: <BR/><BR/>Steps: use the cells subdivision count<BR/>Random: Pick a random color for each cell.|
|__Gradient__ (Gradient)|Provides an additional color palette. This colors are then multiplied onto the image color.<BR/><BR/>Try using this with RandomColor mode and hold interpolation of the gradient to create Piet Mondrian like designs.|
|__ColorMode__ (Int32)|-|
|__Use4xMSAA__ (Boolean)|Apply a rotated grid super sampling (RGSS) to avoid flickering of edges. This requires the effect to be rendered 4 times and has a significant performance overhead. Only enable if flickering is a problem.|
|__TextureFx__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
