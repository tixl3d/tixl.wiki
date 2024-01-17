#  __BlendWithMask__
in [lib.img.use](lib)

___

Blends two images by the brightness of a 3rd mask image.

In the mask, fully black areas will only render that portion of image A, and fully white areas will only render that of image B. Values in between will interpolate between the two.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ImageA__ (Texture2DRequired)|-|
|__ColorA__ (Vector4)|-|
|__ImageB__ (Texture2DRequired)|-|
|__ColorB__ (Vector4)|-|
|__Mask__ (Texture2DRequired)|-|
|__Resolution__ (Int2)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
