#  __SetMaterial__
in [lib.3d.rendering](lib)

___

Sets the physical base rendering (PBR) material for the current RenderTarget which is then used by [DrawMesh] and other PBR rendering operators. Each of the material properties can be controlled by a color or by connecting a texture input.

Please note that color parameter is multiplied to the texture: so to for an emissive texture to be visible, you have to first set the Emissive Color to one.

The base (albedo) color can also be adjusted by the Draw operators.
Please use [CombineMaterialChannels] to combine Roughness, Metallic and Occlusion textures into a single texture that can be connected to the .RoughnessMetallicOcclusion parameter.
For the roughness rendering the draw operators need an IBL texture set by [SetEnvironment] . We uses a default IBL map as a default.


Also see: [HowToDrawThings]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubTree__ (CommandRequired)|-|
|__BaseColor__ (Vector4)|-|
|__BaseColorMap__ (Texture2D)|-|
|__EmissiveColor__ (Vector4)|-|
|__EmissiveColorMap__ (Texture2D)|-|
|__Specular__ (Single)|-|
|__Roughness__ (Single)|-|
|__Metal__ (Single)|-|
|__NormalMap__ (Texture2D)|-|
|__RoughnessMetallicOcclusionMap__ (Texture2D)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
