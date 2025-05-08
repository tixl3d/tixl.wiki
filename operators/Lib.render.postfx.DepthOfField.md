#  __DepthOfField__
in [Lib.render.postfx](lib)

___

Adds a depth of field effect.

Hint: Use a [Locator] and its DistanceToCamera output to use automatic focus distance.

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__TextureBuffer__ (Texture2DRequired)|-|
|__DepthBuffer__ (Texture2DRequired)|-|
|__Amount__ (Single)|Controls the intensity of the blur.<BR/><BR/>Areas that are further away from the focus point are proportionally more blurred.|
|__FocusDistance__ (Single)|Controls how far away from the camera the area is which is not affected by the blur.<BR/><BR/>ProTip: Use a higher "Amount" to make it easier to identify the area of your scene that are in focus. Or use a [Locator] to have a visual helper to define the FocusPoint.|
|__BackgroundColor__ (Vector4)|Defines the BackgroundColor.|
|__MaxSamples__ (Int32)|Controls the fidelity of the effect.<BR/>Higher numbers create smoother results at the cost of rendering speed.|
|__NearFarRange__ (Vector2)|Defines the near and far range of the scene which is affected by the effect.|
|__Command__ (Command)|Internal Input.|
## Outputs
|Name|Type|
|----|---|
|__TextureOut__|T3.Core.DataTypes.Texture2D|
|__Depth__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
