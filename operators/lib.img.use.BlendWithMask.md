#  __BlendWithMask__
in [lib.img.use](lib)

___

Blends two images by the brightness of a 3rd mask image.

In the mask, fully black areas will only render that portion of image A, and fully white areas will only render that of image B. Values in between will interpolate between the two.

___

## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__ImageA__|SharpDX.Direct3D11.Texture2D|Required|
|__ColorA__|System.Numerics.Vector4||
|__ImageB__|SharpDX.Direct3D11.Texture2D|Required|
|__ColorB__|System.Numerics.Vector4||
|__Mask__|SharpDX.Direct3D11.Texture2D|Required|
|__Resolution__|SharpDX.Size2||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
