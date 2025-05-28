#  __SetMaterial__
in [Lib.render.shading](lib)

___

Sets the Physically Based Rendering (PBR) Material for the current RenderTarget which is then used by [DrawMesh] and other PBR rendering operators. Each of the material properties can be controlled by a color and / or by connecting a texture input by using a [LoadImage] operator].

Please note that color parameter is multiplied to the texture: so for an emissive texture to be visible, you have to first set the Emissive Color to white (or 1,1,1).

The base (albedo) color can also be adjusted by the Draw operators.
Please use [CombineMaterialChannels] to combine Roughness, Metallic and Occlusion textures into a single texture that can be connected to the .RoughnessMetallicOcclusion parameter.
For the roughness rendering the draw operators need an IBL texture set by [SetEnvironment] . If [SetEnvironment] is not used there is still a predefined a default IBL .


Also see: [HowToDrawThings]

If no normalmap is available [NormalMap] can be used to generate one.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubTree__ (CommandRequired)|-|
|__BaseColor__ (Vector4)|Defines the Color which is multiplied with the "BaseColorMap".|
|__BaseColorMap__ (Texture2D)|Input for a Diffuse- / Albedo- / ColorMap or Texture via a [LoadImage] Operator.|
|__EmissiveColor__ (Vector4)|Defines the color and brightness with which the material emits light*.<BR/><BR/>Please Note: If an [EmissiveColorMap] is used this must be set to white!<BR/><BR/>*Please Note: As of now: Materials in T3 can not be used to *actually* illuminate scenes. Scenes are lit with a combination of [SetEnvironment] and [Pointlight] Operators.|
|__EmissiveColorMap__ (Texture2D)|Input for a Emissive Color Map via a [LoadImage] Operator.<BR/>Please Note: The "Emissive Color" must be set to white, otherwise the image will always be rendered black.|
|__Specular__ (Single)|Defines how intense the highlights of light sources are visible.|
|__Roughness__ (Single)|Defines how much reflections and highlights are blurred.|
|__Metal__ (Single)|Defines how similar to metal the material reacts to light and reflects the environment.<BR/><BR/>A value of 1 can create a look similar to chrome.|
|__NormalMap__ (Texture2D)|Input for a Normalmap via a [LoadImage] Operator.|
|__RoughnessMetallicOcclusionMap__ (Texture2D)|-|
|__MaterialId__ (String)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
|__Reference__|T3.Core.Rendering.Material.PbrMaterial|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
