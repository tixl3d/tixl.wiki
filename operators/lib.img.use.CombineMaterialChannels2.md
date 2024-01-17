#  __CombineMaterialChannels2__
in [lib.img.use](lib)

___

Combines roughness, metallic, and ambient occlusion texture maps into a single texture for [SetMaterial].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ImageA__ (Texture2DRequired)|-|
|__ColorA__ (Vector4)|-|
|__ImageB__ (Texture2DRequired)|-|
|__ColorB__ (Vector4)|-|
|__ImageC__ (Texture2DRequired)|-|
|__ColorC__ (Vector4)|-|
|__SelectChannel_R__ (Int32)|-|
|__SelectChannel_G__ (Int32)|-|
|__SelectChannel_B__ (Int32)|-|
|__SelectAlphaChannel__ (Int32)|-|
|__GenerateMips__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
