#  __AdvancedFeedback__
in [lib.img.fx](lib)

___

An advanced version of the [FluidFeedback] effect which much more versatile but harder to control.
It also utilizes [DetectEdges] and stabilizes the feedbackback buffer to a meaningful value range and thus avoiding black or overly bright values.

___

## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Command__|T3.Core.DataTypes.Command|Required|
|__Displacement__|System.Single||
|__DisplaceOffset__|System.Single||
|__SampleDistance__|System.Single||
|__Shade__|System.Single||
|__BlurRadius__|System.Single||
|__Twist__|System.Single||
|__Zoom__|System.Single||
|__Rotate__|System.Single||
|__Offset__|System.Numerics.Vector2||
|__ShiftHue__|System.Single||
|__ShiftSaturation__|System.Single||
|__ShiftBrightness__|System.Single||
|__AmplifyEdges__|System.Single||
|__LimitBrights__|System.Single||
|__SampleRadius__|System.Single||
|__IsEnabled__|System.Boolean||
|__Reset__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
