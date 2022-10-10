#  __DirectionalBlur__
in [lib.img.adjust](lib)

___

Blurs the incoming image along a direction angle. 
You can override the angle and strength through an FXTexture with...

R - Angle
G - Strength

___

## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Image__|SharpDX.Direct3D11.Texture2D|Required|
|__Size__|System.Single||
|__Samples__|System.Single||
|__Angle__|System.Single||
|__FxAngleFactor__|System.Single||
|__FxSizeFactor__|System.Single||
|__Resolution__|SharpDX.Size2||
|__Wrap__|SharpDX.Direct3D11.TextureAddressMode||
|__FxTextures__|SharpDX.Direct3D11.Texture2D||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
