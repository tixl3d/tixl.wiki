#  __DisplacePoints2d__
in [lib.point.modify](lib)

___

Applies a displacement to the currenty point position.
This operator modifies the incoming buffer and thus can be used for simulations with [KeepPoints].


___

## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__DisplaceAmount__|System.Single||
|__DisplaceOffset__|System.Single||
|__Twist__|System.Single||
|__Texture__|SharpDX.Direct3D11.Texture2D|Required|
|__Center__|System.Numerics.Vector3||
|__TextureScale__|System.Numerics.Vector2||
|__TextureRotate__|System.Numerics.Vector3||
|__TextureMode__|SharpDX.Direct3D11.TextureAddressMode||
|__SampleRadius__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
