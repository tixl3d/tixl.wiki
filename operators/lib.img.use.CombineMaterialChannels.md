#  __CombineMaterialChannels__
in [lib.img.use](lib)

___

Combines roughness, metallic, and ambient occlusion texture maps into a single texture for [SetMaterial].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Roughness__ (Texture2DRequired)|-|
|__Metallic__ (Texture2DRequired)|-|
|__Occlusion__ (Texture2DRelevant)|-|
|__Resolution__ (Int2)|-|
|__GenerateMips__ (Boolean)|-|
|__RemapRoughness__ (Curve)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
