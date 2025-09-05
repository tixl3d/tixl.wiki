#  __ChromaticDistortion__
in [Lib.image.fx.distort](lib)

___

Simulates an imaging error of optical camera lenses that manifests itself as blurring or discoloration at the outer edges.

Also see [ChromaticAberration]

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAberration] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__Center__ (Vector2)|Offsets the center of the effect.|
|__Size__ (Single)|Controls the intensity of the effect.|
|__Colorize__ (Single)|Tints the image yellow.|
|__Distort__ (Single)|Controls intensity of lens distortion.<BR/>|
|__DistortOffset__ (Single)|Uniformly scales the image to fix unwanted effects at the edges when using "distort" setting.|
|__ScaleImage__ (Single)|Uniformly scales the image without cutting the edges.|
|__SampleCount__ (Int32)|Controls the fidelity of the effect.<BR/>Higher numbers create smoother results at the cost of rendering speed.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
