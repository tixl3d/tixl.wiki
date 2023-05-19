#  __RenderTarget__
in [lib.img.generate](lib)

___

The primary method of rending 3d data into a 2d  image textue. 

You will need this for all post processing image effects and many other things.

Some notes
------------------
If resolution is...
- [0,0] the current requests resolution of the output window is being used
- for image fx operators, negative resolutions will use the incomming resolution.

All other settings using custom resolutions. The max. resolution is depends on your graphics hardware  and is normally 16k.


TextureReference can be used for feedback effects.

You will need a depth buffer for all Z-Buffer sorting.
Combining depth buffer with MultiSampling requires internal down sampling: This basically means doubling the GPU memory consumption.



___

## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|SharpDX.Direct3D11.Texture2D|
|__DepthBuffer__|SharpDX.Direct3D11.Texture2D|
|__VelocityBuffer__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Command__|T3.Core.DataTypes.Command|Required|
|__Resolution__|SharpDX.Size2||
|__ClearColor__|System.Numerics.Vector4||
|__TextureFormat__|SharpDX.DXGI.Format||
|__WithDepthBuffer__|System.Boolean||
|__Clear__|System.Boolean||
|__GenerateMips__|System.Boolean||
|__TextureReference__|T3.Core.DataTypes.RenderTargetReference||
|__Multisampling__|System.Int32||
|__EnableUpdate__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
