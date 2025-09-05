#  __KeyColor__
in [Lib.image.color](lib)

___

A simple color keyer.
This can be used to select a color / range of colors in a 2D image / rendering / video to replace it with something else. For example, with a different color or turn it transparent.
This can be used for Bluescreen / Greenscreen footage.
Useful combinations: [LoadImage], [PlayVideo], [PlayVideoClip]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__Key__ (Vector4)|-|
|__Exposure__ (Single)|-|
|__WeightHue__ (Single)|-|
|__WeightSaturation__ (Single)|-|
|__WeightBrightness__ (Single)|-|
|__Amplify__ (Single)|-|
|__Choke__ (Single)|-|
|__Return__ (Int32)|-|
|__Background__ (Vector4)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
