#  __SetMaterial__
in [lib.3d.rendering](lib)

___

Sets the phyical base rendering (PBR) material for the current RenderTarget which is then used by [DrawMesh] and other PBR rendering operators. Each of the material properties can be controlled by a color or by connecting a texture input.

Please note that color parameter is multiplied to the texture: so to for an emissive texture to be visible, you have to first set the Emissive Color to one.

The base (albedo) color can also be adjusted by the Draw operators.

For the roughness rendering the draw operators need an IBL texture set by [SetEnviroment] . We uses a default IBL map as a default.


Also see: [HowToDrawThings]

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__SubTree__|T3.Core.DataTypes.Command|Required|
|__BaseColor__|System.Numerics.Vector4||
|__BaseColorMap__|SharpDX.Direct3D11.Texture2D||
|__EmissiveColor__|System.Numerics.Vector4||
|__Specular__|System.Single||
|__Roughness__|System.Single||
|__Metal__|System.Single||
|__NormalMap__|SharpDX.Direct3D11.Texture2D||
|__RoughnessSpecularMetallicOcclusionMap__|SharpDX.Direct3D11.Texture2D||
|__EmissiveColorMap__|SharpDX.Direct3D11.Texture2D||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
