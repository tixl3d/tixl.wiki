#  __RenderWithMotionBlur__
in [lib.img.use](lib)

___

This will render multiple instances of the incoming op each pass with slightly offset local time. Its primary purpose is to increase rendering quality for output with Render to Image Sequences or Video. Depending on the complexity of the graph, this effect can be very slow. You can use [HasTimeChanged] with Mode=AdvancedWithMotionBlur to trigger updates to the first pass. This can be useful for simulation or feedback effects. Tip: When rendering videos or sequences, you can override the sample count.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2DRequired)|-|
|__Passes__ (Int32)|-|
|__Strength__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
