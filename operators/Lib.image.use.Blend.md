#  __Blend__
in [Lib.image.use](lib)

___

Blends two images.

If you want do cross fade (mix) images, consider using [BlendImages]

All blend ops and similar: [BlendImages] [Blend] [BlendWithMask] [Combine3Images]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ImageA__ (Texture2DRequired)|The background image defining the resolution of the output.|
|__ColorA__ (Vector4)|A color multiplied onto the background image|
|__ImageB__ (Texture2DRequired)|The image blended on top of the background image.|
|__ColorB__ (Vector4)|A optional color multiplied. The alpha channel can be used to fade out the image.<BR/><BR/>Consider connecting this to a [SampleGradient].|
|__BlendMode__ (Int32)|Various blending modes for the colors.|
|__AlphaMode__ (Int32)|Various modes for how the alpha channels are combined.|
|__NormalForUpperHalf__ (Boolean)|If used with blend-modes other than normal, that blend mode will only be used for if the alpha channel is below 0.5.<BR/>Above that the image will be fully blended with normal mode.<BR/><BR/>As an example: If blended with Screen-mode...<BR/>- Alpha= 0.0: none of the image will be visible<BR/>- Alpha = 0.5: the image will be fully visible with screen mode<BR/>- Alpha = 1.0: the image will be fully visible with normal mode<BR/><BR/>|
|__ScaleMode__ (Int32)|-|
|__GenerateMips__ (Boolean)|Generated MipMap levels. Please read the "Realtime Rendering for Artists" wiki page for mode details.|
|__Resolution__ (Int2)|The target resolution. Please make sure the check the documentation on how T3 handles resolutions.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
