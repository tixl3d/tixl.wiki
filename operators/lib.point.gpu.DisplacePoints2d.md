#  __DisplacePoints2d__
in [lib.point.gpu](lib)

___

Applies a displacement to the currenty point position.
This operator modifies the incoming buffer and thus can be used for simulations with [KeepPoints].


___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__DisplaceAmount__|System.Single|Optional|
|__DisplaceOffset__|System.Single|Optional|
|__Twist__|System.Single|Optional|
|__Texture__|SharpDX.Direct3D11.Texture2D|Required|
|__Center__|System.Numerics.Vector3|Optional|
|__TextureScale__|System.Numerics.Vector2|Optional|
|__TextureRotate__|System.Numerics.Vector3|Optional|
|__TextureMode__|SharpDX.Direct3D11.TextureAddressMode|Optional|
|__SampleRadius__|System.Single|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
