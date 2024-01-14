#  __LoadObjAsPoints__
in [lib.point.helper](lib)

___

Loads an OBJ point cloud file. These files can be generated with Blender or MeshLab and can contain color information.

You can use selected operators like [DrawBillboards] that can use the point rotation attribute (XYZW)  as RGBA. This is a hack.

You can also use the [Lineertices] mode to import obj with line definitions and draw them as lines like so:
[LoadObjAsPoints]→[PrepareSvgLineTransition]→[ListToBuffer]→[DrawLinesBuildup]


 

___

## Outputs
| Name       | Type                             |
| ---------- | -------------------------------- |
| __Points__ | T3.Core.DataTypes.StructuredList |
## Parameters
| Name        | Type          | Relevancy |
| ----------- | ------------- | --------- |
| __Path__    | System.String |           |
| __Mode__    | System.Int32  |           |
| __Sorting__ | System.Int32  |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
