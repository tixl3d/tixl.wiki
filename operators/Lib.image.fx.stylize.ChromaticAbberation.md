#  __ChromaticAbberation__
in [Lib.image.fx.stylize](lib)

___

Simulates an imaging error of optical camera lenses that manifests itself as blurring or discoloration at the outer edges.

Also see [ChromaticDistortion]

Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Size__ (Single)|Controls how far the individual colors are shifted away from each other at the edges of the image.|
|__Strength__ (Single)|Controls the intensity of discoloration at the edges of the image.|
|__SampleCount__ (Int32)|Controls the fidelity of the effect.<BR/>Higher numbers create smoother results at the cost of rendering speed.|
|__Distort__ (Single)|Simulates lense distortion.<BR/>Negative values stretch the edges of the image outwards. Positive values pull them inwards.|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
