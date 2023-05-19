#  __DepthOfField__
in [lib.3d.postfx](lib)

___

Adds a depth of field effect.

Hint: Use a [Locator] and its DistanceToCamera output to use automatic focus distance.

___

## Outputs
|Name|Type|
|----|---|
|__TextureOut__|SharpDX.Direct3D11.Texture2D|
|__Depth__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__TextureBuffer__|SharpDX.Direct3D11.Texture2D|Required|
|__DepthBuffer__|SharpDX.Direct3D11.Texture2D|Required|
|__Amount__|System.Single||
|__FocusDistance__|System.Single||
|__BackgroundColor__|System.Numerics.Vector4||
|__MaxSamples__|System.Int32||
|__NearFarRange__|System.Numerics.Vector2||
|__Command__|T3.Core.DataTypes.Command||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
