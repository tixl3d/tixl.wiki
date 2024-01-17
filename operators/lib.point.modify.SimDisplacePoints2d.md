#  __SimDisplacePoints2d__
in [lib.point.modify](lib)

___

Applies a displacement to the currently point position.
This operator modifies the incoming buffer and thus can be used for simulations with [KeepPoints].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|-|
|__DisplaceAmount__ (Single)|-|
|__DisplaceOffset__ (Single)|-|
|__Twist__ (Single)|-|
|__Texture__ (Texture2DRequired)|-|
|__Center__ (Vector3)|-|
|__TextureScale__ (Vector2)|-|
|__TextureRotate__ (Vector3)|-|
|__TextureMode__ (TextureAddressMode)|-|
|__SampleRadius__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
