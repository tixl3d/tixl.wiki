#  __CombineMaterialChannels2__
in [Lib.image.use](lib)

___

Combines roughness, metallic, and ambient occlusion texture maps into a single texture for [SetMaterial].

If no normalmap is available [NormalMap] can be used to generate one.

Newer version: [CombineMaterialChannels2]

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
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
