#  __RenderTarget__
in [lib.img.generate](lib)

___

The primary method of rendering 3D data into a 2D image texture. You will need this for all post-processing image effects and many other applications.

Some notes:
------------------
If the resolution is:
- [0,0], the current resolution request of the output window is used.
- For image fx operators, negative resolutions will use the incoming resolution.

All other settings using custom resolutions. The maximum resolution depends on your graphics hardware and is normally 16k.

TextureReference can be used for feedback effects.

You will need a depth buffer for all Z-Buffer sorting.
Combining a depth buffer with MultiSampling requires internal downsampling: This basically means doubling the GPU memory consumption.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|-|
|__Resolution__ (Int2)|-|
|__ClearColor__ (Vector4)|-|
|__TextureFormat__ (Format)|-|
|__WithDepthBuffer__ (Boolean)|-|
|__Clear__ (Boolean)|-|
|__GenerateMips__ (Boolean)|-|
|__TextureReference__ (RenderTargetReference)|-|
|__Multisampling__ (Int32)|-|
|__EnableUpdate__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|SharpDX.Direct3D11.Texture2D|
|__DepthBuffer__|SharpDX.Direct3D11.Texture2D|
|__VelocityBuffer__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
