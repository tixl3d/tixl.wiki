#  __RenderTarget__
in [Lib.image.generate.basic](lib)

___

The primary method of rendering 3D data into a 2D image texture. You will need this for all post-processing image effects and many other applications.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|-|
|__Resolution__ (Int2)|Overrides the default resolution or the resolution of the Output-window.<BR/><BR/>If the resolution is:<BR/>- [0,0], the current resolution requested by the Output window is used.<BR/>- For image fx operators, negative resolutions will use the incoming resolution.<BR/><BR/>All other settings using custom resolutions. <BR/>The maximum resolution depends on your graphics hardware and is normally 16k.<BR/>|
|__Clear__ (Boolean)|-|
|__ClearColor__ (Vector4)|Defines the RGBA value of the world background.<BR/><BR/>This setting can be transparent to composite the rendered image over another background.|
|__Multisampling__ (Int32)|Selects the quality level of the Multisample anti-aliasing (MSAA). <BR/><BR/>Higher values create smoother and less pixelated results but can have a high performance impact on slow GPUs (Graphics Cards).<BR/><BR/>For details see: https://en.wikipedia.org/wiki/Multisample_anti-aliasing|
|__TextureFormat__ (Format)|-|
|__WithDepthBuffer__ (Boolean)|You will need a depth buffer for all Z-Buffer sorting.<BR/>Combining a depth buffer with MultiSampling requires internal downsampling: This basically means doubling the GPU memory consumption.|
|__GenerateMips__ (Boolean)|-|
|__TextureReference__ (RenderTargetReference)|In combination with [UseRenderTarget] this can be used for feedback effects.|
|__EnableUpdate__ (Boolean)|Enables / Disables rendering. This can be very useful when connected to [Once] for caching the rendering after an initial update.|
## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|T3.Core.DataTypes.Texture2D|
|__DepthBuffer__|T3.Core.DataTypes.Texture2D|
|__VelocityBuffer__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
