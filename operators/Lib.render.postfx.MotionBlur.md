#  __MotionBlur__
in [Lib.render.postfx](lib)

___

Applies a post processing motion blur to a RenderTarget texture and its DepthBuffer.

See also [RenderWithMotionBlur] for an operator using multi-pass rendering to achieve high quality at the cost of more resources. 
Designed primarily for video rendering, it can also be used for real-time applications with just a few passes, in simple scenes or on fast hardware.

Also see [DepthOfField]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__DepthMap__ (Texture2DRequired)|-|
|__CameraReference__ (ObjectRequired)|-|
|__SampleCount__ (Int32)|Controls the fidelity of the effect.<BR/>Higher numbers create smoother results at the cost of rendering speed.|
|__Strength__ (Single)|Controls the strength of the blur.<BR/><BR/>ProTip: For precise adjustment, it can be helpful to reduce the passes to very low settings making the strength clearly visible.|
|__ClampEffect__ (Single)|Controls how much the intensity of the motion blur of very fast image elements differs from slower ones. |
|__VelocityOffset__ (Vector3)|An additional offset that can be used to fake motion blur for static cameras.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
