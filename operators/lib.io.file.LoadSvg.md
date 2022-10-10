#  __LoadSvg__
in [lib.io.file](lib)

___

Loads an SVG file as points so it can be rendered as points or lines.

The supported SVG feature set is very basic and depending on your exporting applications, elements could be missing or not correctly representated.

Missing SVG features include:
- Masking
- Text
- Fill
- Effects
- Stroke styles like dashes

The "ImportAs Lines" mode inserts double points so closed shapes will be closed when rendering lines.

To draw the SVG you can convert the list to a GPU point buffer with [ListToBuffer] and then [DrawLines].

Also see:
[PrepareSvgLineTransition], [SvgLineTransitionExample]


___

## Outputs
|Name|Type|
|----|---|
|__ResultList__|T3.Core.DataTypes.StructuredList|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__FilePath__|System.String|Required|
|__Scale__|System.Single||
|__CenterToBounds__|System.Boolean||
|__ScaleToBounds__|System.Boolean||
|__ImportAs__|System.Int32||
|__ReduceFactor__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
