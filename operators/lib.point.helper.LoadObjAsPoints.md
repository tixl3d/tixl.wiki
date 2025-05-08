#  __LoadObjAsPoints__
in [Lib.point.helper](lib)

___

Loads an OBJ point cloud file. These files can be generated with Blender or MeshLab and can contain color information.

You can use selected operators like [DrawBillboards] that can use the point rotation attribute (XYZW) as RGBA. This is a hack.

You can also use the [LineVertices] mode to import OBJ files with line definitions and draw them as lines like so:
[LoadObjAsPoints]->[PrepareSvgLineTransition]->[ListToBuffer]->[DrawLinesBuildup]


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Path__ (String)|-|
|__Mode__ (Int32)|-|
|__Sorting__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Points__|T3.Core.DataTypes.StructuredList|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
