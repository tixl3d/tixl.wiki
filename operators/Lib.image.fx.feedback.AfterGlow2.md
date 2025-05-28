#  __AfterGlow2__
in [Lib.image.fx.feedback](lib)

___

Creates an afterglow effect for moving images

Other Useful Ops for a PostFX Pipeline: [MotionBlur] [DepthOfField] [ChromaticAbberation] [Glow] [Grain] [Blur]

All Feedback Ops: [FluidFeedback] [AdvancedFeedback] [AdvancedFeedback2]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__DecayRate__ (Single)|Defines how quickly the afterglow fades|
|__GlowImpact__ (Single)|Controls the intensity of a glow effect|
|__BlurAmount__ (Single)|Controls how much the images created by the afterglow effect are blurred|
|__Color__ (Vector4)|Defines a color that is added to the afterglow|
|__OrgColor__ (Vector4)|Defines a color that is added to the original image|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|
|__CombinedLayers__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
