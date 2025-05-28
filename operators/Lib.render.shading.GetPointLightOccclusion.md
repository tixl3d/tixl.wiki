#  __GetPointLightOccclusion__
in [Lib.render.shading](lib)

___

Returns a float list with the visibility of the current point lights.

This means: This operator can recognize if a pointlight is being occluded by another object. It can be used to control the intensity of effects like [LenseFlare], glow, godrays etc.

Use the Operator called [UseRenderTarget] to get a reference to the current rendertarget and connect its Depth-output.
The output value can then be connected to [LenseFlareSetup] Brightness parameter.

[UseRenderTarget] -> [GetPointLightOcclusion] -> [LenseFlareSetup]



___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__DepthMap__ (Texture2DRequired)|-|
|__NearFarRange__ (Vector2)|-|
|__LightIndex__ (Int32)|-|
|__Damping__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Occlusion__|System.Single|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
