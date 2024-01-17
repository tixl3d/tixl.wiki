#  __DirectionalBlur__
in [lib.img.adjust](lib)

___

Blurs the incoming image along a directional angle.

You can override the angle and strength through an FXTexture with:
R - Angle
G - Strength

Using an effects texture, especially one that is a blurred version of the input image, is particularly interesting.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__Size__ (Single)|-|
|__Samples__ (Single)|-|
|__Angle__ (Single)|-|
|__FxAngleFactor__ (Single)|-|
|__FxSizeFactor__ (Single)|-|
|__Resolution__ (Int2)|-|
|__Wrap__ (TextureAddressMode)|-|
|__FxTextures__ (Texture2D)|-|
|__RefinementPass__ (Boolean)|-|
|__RefinementSamples__ (Int32)|-|
|__RefineSizeFactor__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
