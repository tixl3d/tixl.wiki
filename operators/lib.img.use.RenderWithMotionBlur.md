#  __RenderWithMotionBlur__
in [lib.img.use](lib)

___

This will render multiple instances of the incoming op each pass with slightly offset local time.

It's primary purpose for increasing rendering quality for output with Render to Image Sequences or Video. Depending on the complexity of the graph this effect but very slow. 

You can use [HasTimeChanged] with Mode= AdvancedWithMotionBlur to trigger updates to the first pass. This can be useful to simulation or feedback effects.

Tip: When rendering videos or sequences you can override the sample count.

___

## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Texture__|SharpDX.Direct3D11.Texture2D|Required|
|__Passes__|System.Int32||
|__Strength__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
