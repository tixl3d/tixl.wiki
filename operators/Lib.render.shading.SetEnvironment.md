#  __SetEnvironment__
in [Lib.render.shading](lib)

___

Sets the image based lighting (IBL) for the current RenderTarget. This texture can then be used by drawing operators for physically based rendering (PBR) further left in the graph.
The Operators needed are: [LoadImage] -> [TextureToCubeMap] -> [SetEnvironment]


Some background information: a standard technology for rendering is to use environment textures that store various degrees of roughness in their mip map levels: fully reflective chrome in the highest resolution and very blurry/diffuse reflections in the lower levels. This is not just done be blurring, though: a single ultra bright pixel (E.g. the sun) can brighten the complete diffuse reflection. This computation is very(!) expensive and should not be done in real-time for high resolution environment maps.

To compute this IBL map [SetEnvironment] needs a cube map texture. As of now you can load equirectangular HDR maps only in DDS format and convert them with a [TextureToCubemap]. We are working on making this more convenient. You can also use procedural image textures for this.

NOTICE: For the background environment to have the correctly alignment, the camera must be set after the environment:

[DrawMesh]->[SetMaterial]->[SetPointLight]->[SetEnvironment]->[SetCamera].

Also see: [HowToDrawThings]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubTree__ (CommandRequired)|-|
|__CubeMap__ (Texture2DRequired)|Cubemap input to overwrite the default cubemap.<BR/>This can be used with the [TextureToCubeMap] Operator.|
|__UpdateLive__ (Boolean)|Refreshes any changes to the image and exposure settings. This can be kept turned on but will significantly decrease rendering performance.<BR/><BR/>If turned on this allows animated "Exposure"-Values and live changes in the incoming image.|
|__Exposure__ (Single)|Defines the intensity with which the scene is illuminated by the image.<BR/><BR/>If changing this value has no effect temporarily turn on and off the "UpdateLive" setting.<BR/>|
|__RenderBackground__ (Boolean)|If turned on the environment will be visible to the camera by being mapped on a sphere-mesh around the scene.|
|__BackgroundBlur__ (Single)|Defines how much the image on the sphere in the background is blurred.<BR/>|
|__BackgroundColor__ (Vector4)|Tints the Background with the selected color.<BR/><BR/>Does not affect the color of the light and / or reflection.|
|__BackgroundDistance__ (Single)|Sets the radius for the sphere mesh that surrounds the scene.<BR/><BR/>ProTip: Clipping of the Background can be prevented either by this setting or by the "NearFarClip" settings in the used camera.|
|__QualityFactor__ (Single)|A factor that is apply to the sample count for the different roughness levels.<BR/>When enabling Live update this is Significant(!) impact on your rendering performance, so turning this down until it the artifacts are noticable. |
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
