#  __DepthOfField__
in [lib.3d.postfx](lib)

___

Adds a depth of field effect.

Hint: Use a [Locator] and its DistanceToCamera output to use automatic focus distance.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__TextureBuffer__ (Texture2DRequired)|-|
|__DepthBuffer__ (Texture2DRequired)|-|
|__Amount__ (Single)|-|
|__FocusDistance__ (Single)|-|
|__BackgroundColor__ (Vector4)|-|
|__MaxSamples__ (Int32)|-|
|__NearFarRange__ (Vector2)|-|
|__Command__ (Command)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOut__|SharpDX.Direct3D11.Texture2D|
|__Depth__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
