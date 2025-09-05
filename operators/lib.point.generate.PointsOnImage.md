#  __PointsOnImage__
in [Lib.point.generate](lib)

___

Uses the image brightness to emit points.

WARNING: this is extremely slow for high resolution. We recommend setting fixed resolutions like 512x512px.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__IsEnabled__ (Boolean)|In certain situations you can save resources by disabling update.<BR/>E.g. you could use [Once] to only compute a single distribution if Image and Seed do not change.|
|__Count__ (Int32)|The count of emitted points. Note that the resolution of the connected image has a larger impact on performance than the number of points.|
|__GainAndBias__ (Vector2)|Applies bias and gain before sampling the image. This can be useful to increase the contrast of the distribution.|
|__ScatterWithinPixel__ (Single)|On images with very small resolution the pixels can become noticeable. This parameter scatters the points within the pixels.<BR/>Values larger than one add additional scattering.|
|__ApplyColorToPoints__ (Boolean)|Samples the image color (including alpha) to the Point attribute. If disabled, points will be white.|
|__Seed__ (Int32)|A random seed. Consider connecting [CountInt] to add animated dithering.|
|__ColorWeight__ (Vector4)|-|
|__ClampThreshold__ (Single)|-|
|__Mode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__OutputPoints__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
