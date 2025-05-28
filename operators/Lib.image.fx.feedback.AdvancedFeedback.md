#  __AdvancedFeedback__
in [Lib.image.fx.feedback](lib)

___

An advanced version of the [FluidFeedback] effect is much more versatile but harder to control. It also utilizes [DetectEdges] and stabilizes the feedback buffer to a meaningful value range, thus avoiding black or overly bright values.


All Feedback Ops: [FluidFeedback] [AdvancedFeedback] [AdvancedFeedback2]

Also see [AfterGlow2]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|-|
|__Displacement__ (Single)|-|
|__Shade__ (Single)|-|
|__BlurRadius__ (Single)|-|
|__SampleDistance__ (Single)|-|
|__SampleRadius__ (Single)|-|
|__Twist__ (Single)|-|
|__Zoom__ (Single)|-|
|__Rotate__ (Single)|-|
|__Offset__ (Vector2)|-|
|__DisplaceOffset__ (Single)|-|
|__ShiftHue__ (Single)|-|
|__ShiftSaturation__ (Single)|-|
|__ShiftBrightness__ (Single)|-|
|__LimitBrights__ (Single)|-|
|__AmplifyEdges__ (Single)|-|
|__Reset__ (Boolean)|-|
|__IsEnabled__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
