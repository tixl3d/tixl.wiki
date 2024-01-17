#  __Glow__
in [lib.img.fx](lib)

___

Adds a bloom effect to the incoming image. It uses multiple resolution passes and is reasonably fast.

You can use the Offset parameter as a threshold for 'glowing' content.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2DRequired)|-|
|__BlurRadius__ (Single)|-|
|__Samples__ (Single)|-|
|__GlowAmount__ (Single)|-|
|__Offset__ (Single)|-|
|__Color__ (Vector4)|-|
|__AmplifyFineBlur__ (Single)|-|
|__BlendMode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__ImgOutput__|SharpDX.Direct3D11.Texture2D|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
