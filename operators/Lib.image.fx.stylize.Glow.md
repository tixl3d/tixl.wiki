#  __Glow__
in [Lib.image.fx.stylize](lib)

___

Adds a bloom effect to the incoming image. It uses multiple resolution passes and is reasonably fast.

You can use the Offset parameter as a threshold for 'glowing' content.

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2DRequired)|-|
|__Radius__ (Single)|Controls how much the glow effect is blurred.<BR/><BR/>When heavily blurred, the effect consequently loses intensity.|
|__Intensity__ (Single)|Controls the intensity of the bloom effect.|
|__AmplifyCore__ (Single)|Further controls the intensity of the glow effect.|
|__Threshold__ (Single)|Controls the brightness of the image and helps to control which areas of the image are included in the effect.|
|__Color__ (Vector4)|Colorizes the Bloom effect.|
|__Samples__ (Single)|Controls the fidelity of the effect.<BR/>Higher numbers create smoother results at the cost of rendering speed.|
|__BlendMode__ (Int32)|Selects how the effect is blended into the image.|
## Outputs
|Name|Type|
|----|---|
|__ImgOutput__|T3.Core.DataTypes.Texture2D|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
