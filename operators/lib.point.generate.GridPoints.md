#  __GridPoints__
in [lib.point.generate](lib)

___

Creates a buffer of GPU points distributed on a rectangular grid.

Tips:
Set any of the counts to 1 to create plane of points.
Switch the SizeMode to set if the scaling refers to the the padding between the points or the size of the volume.


___

## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__CountX__|System.Int32||
|__CountY__|System.Int32||
|__CountZ__|System.Int32||
|__Size__|System.Numerics.Vector3||
|__Scale__|System.Single||
|__Center__|System.Numerics.Vector3||
|__W__|System.Single||
|__OrientationAxis__|System.Numerics.Vector3||
|__OrientationAngle__|System.Single||
|__Pivot__|System.Numerics.Vector3||
|__SizeMode__|System.Int32||
|__Tiling__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
