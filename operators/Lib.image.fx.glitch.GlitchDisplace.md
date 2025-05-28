#  __GlitchDisplace__
in [Lib.image.fx.glitch](lib)

___

Takes the incoming image and applies an image effect that glitches and displaces parts of the image to mimic lossy signals, broken videofiles, codec glitches etc.

Vaguely similar Op: [SortPixelGlitch]


Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Rows__ (Int32)|Defines how many glitch bars are generated vertically|
|__Columns__ (Int32)|Defines how many glitch bars are generated horizontally|
|__Size__ (Single)|Scales the size of the glitch elements<BR/>High value can make this effect take a lot of ressources|
|__Amount__ (Single)|Defines the overall intensity of the effect|
|__Threshold__ (Single)|Defines based on the method which part of the image the effect is applied to|
|__Stretch__ (Vector2)|Scales the glitching bars<BR/>X = width<BR/>Y = height|
|__Offset__ (Vector2)|Randomly offsets the bars<BR/>X = horizontally<BR/>Y = vertically|
|__Scatter__ (Vector2)|Randomly scatters the position of the glitch elements|
|__ScatterStretch__ (Vector2)|Defines the maximum distance of the scattering|
|__ScatterOffset__ (Vector2)|-|
|__Colorize__ (Vector4)|Defines a color that is added to the elements|
|__ColorRatio__ (Single)|Defines the color intensity|
|__Seed__ (Int32)|Random seed for the glitch effect|
|__OverridePoints__ (BufferWithViews)|-|
|__Mode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Output2__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
