#  __Bloom__
in [Lib.image.fx.blur](lib)

___

An more versatile and faster version of [Glow]. 

This uses a down sampling and blurring cascade to create multiple blurred copies of the original image and then combines these layer additively while applying a gradient.

Please also try the presets and check the documentation of the parameters.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Intensity__ (Single)|The overall intensity values below 1 are hardly noticable.|
|__ColorWeights__ (Vector4)|Colors to calculate the initial luminaticy used for the glow. This can be useful for limiting the effect on certain colors.<BR/>The default values are the NTSC perception of color channels.<BR/><BR/>Reducint the alpha channel blends these colors to gray.|
|__Threshold__ (Single)|Limit the glow to brighter areas.|
|__GlowGradient__ (Gradient)|Can be used the colorize or shape the glow. <BR/>Its multiplied onto each blur kernel with the more blurred levels on the right.<BR/><BR/>TIP:<BR/>- You can also adjust the brightness above 1 (hold CTRL while dragging the brightness slider) so amplify levels like the core.|
|__GainAndBias__ (Vector2)|This can be used to shape the distribution of the blur kernels<BR/><BR/>Lower curves focus on the core, higher curves on the blurred parts.<BR/><BR/>Many settings cause artifacts, but when used suptely  can be very useful for crafting a look.|
|__MaxLevels__ (Int32)|The number of blur levels applied. The maximum is 12 (which should be enough for most resolutions).<BR/><BR/>In most scenarious you wouldn't adjust this, but in edges scenarios, it might help to optimize performance of craft special looks.|
|__Blur__ (Single)|Offsets the blur amount. This might be useful to craft looks (e.g. to limit the glow spread).<BR/><BR/>But it will cause noticable artifacts.|
|__Clamp__ (Boolean)|Clamp the blur kernels before combining. <BR/>This will give a slightly different look. It will _NOT_ clamp the results. Use [ToneMap] for that.|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
