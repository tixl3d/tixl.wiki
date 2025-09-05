#  __DetectMotion__
in [Lib.image.analyze](lib)

___

Uses motion history or difference to detect changes in an image.
This might be useful for tracking.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__VideoTexture__ (Texture2DRequired)|-|
|__VideoFrameIndex__ (Int32Relevant)|For video inputs with frames different that 60fps (or the current refresh rate) you should pass in the frame count here.<BR/><BR/>This will prevent flickering.|
|__Method__ (Int32)|-|
|__BackgroundFade__ (Single)|-|
|__RemapColor__ (Boolean)|Enable color remap using the gradient below.|
|__RemapGradient__ (Gradient)|If enabled, can be used to increase contrast and reduce noise or key colors.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
