#  __LoadSvg__
in [Lib.point.io](lib)

___

Loads an SVG file as points so it can be rendered as points or lines. The supported SVG feature set is very basic, and depending on your exporting applications, elements could be missing or not correctly represented. Missing SVG features include: - Masking - Text - Fill - Effects - Stroke styles like dashes The "ImportAs Lines" mode inserts double points so closed shapes will be closed when rendering lines. To draw the SVG, you can convert the list to a GPU point buffer with [ListToBuffer] and then use [DrawLines]. Also see: [PrepareSvgLineTransition], [SvgLineTransitionExample]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__FilePath__ (String)|-|
|__Scale__ (Single)|-|
|__CenterToBounds__ (Boolean)|-|
|__ScaleToBounds__ (Boolean)|-|
|__ImportAs__ (Int32)|-|
|__ReduceFactor__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__ResultList__|T3.Core.DataTypes.StructuredList|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
