#  __GodRays__
in [Lib.render.postfx](lib)

___

Uses the z-buffer to draw god rays.

A different approach [LightRaysFx]

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|Image Input <BR/>usually [Camera] -> [RenderTarget]|
|__DepthBuffer__ (Texture2DRequired)|DepthBuffer Input<BR/>e.g. from [RenderTarget]|
|__CameraReference__ (ObjectRequired)|[Reference] from [Camera] Output|
|__LightPosition__ (Vector3Required)|Center / Position of the Lightsource<BR/>ProTip: Use the position of a [Locator] for a [Pointlight] and as an Input|
|__RayColor__ (Vector4)|Selects a color that is multiplied with the rays|
|__OriginalColor__ (Vector4)|Tints / Multiplies a color with the original image input|
|__Samples__ (Int32)|Controls the amount of samples.<BR/>Higher values create smoother and brighter results at the price of performance|
|__CenterIntensity__ (Single)|Defines the intensity of the effect|
|__RayIntensity__ (Single)|Defines the brightness of the beams|
|__Decay__ (Single)|Defines the degree to which the effect decreases with greater distance from the light source.|
|__ShiftDepth__ (Single)|Defines the image depth up to which the effect should be applied|
|__Size__ (Single)|Scales the samples to the depth of the image|
|__Offset__ (Single)|Scales the image effect separately from the original image|
|__BlurSamples__ (Int32)|Amount of Blur samples|
|__BlurSize__ (Single)|Size of the blur effect|
|__BlurOffset__ (Single)|Blur effect offset|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
