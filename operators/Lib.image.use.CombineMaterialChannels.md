#  __CombineMaterialChannels__
in [Lib.image.use](lib)

___

Combines roughness, metallic, and ambient occlusion texture maps that are loaded with [LoadImage] into a single texture for [SetMaterial] to create PBR Materials.

If no normalmap is available [NormalMap] can be used to generate one.

Older version: [CombineMaterialChannels2]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Roughness__ (Texture2DRequired)|Input for a RoughnessMap via a [LoadImage] Operator.|
|__Metallic__ (Texture2DRequired)|Input for a MetallicMap via a [LoadImage] Operator.|
|__Occlusion__ (Texture2DRelevant)|Input for a AmbientOcclusionMap via a [LoadImage] Operator.|
|__Resolution__ (Int2)|Overwrite the resolution of the input image.|
|__GenerateMips__ (Boolean)|Enables the generation of Mipmaps which ensure that textures also look good from different distances and angles.|
|__RemapRoughness__ (Curve)|Hold the "Alt" key and left click to create points on the curve to fine tune how the loaded roughness map is used.<BR/>Right click on the points opens more options such as interpolation etc.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
