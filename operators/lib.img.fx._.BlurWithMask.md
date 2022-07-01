#  __BlurWithMask__
in [lib.img.fx._](lib)

___

Applying a masked blur can be a very powerful effect for simulating tilt shift cameras (with [LinearRamp] or depth of field (with [Blob]). 
It can be also useful for fade in transitions.

Tips:
- Also try to apply it with animated patterns like [FractalNoise].
- Some additional effects can be achived by increasing .MaskContrast and animating .MaskOffset.
- MaskContrast of -1 will invert the mask.



___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Size__|System.Single|Optional|
|__Samples__|System.Single|Optional|
|__Color__|System.Numerics.Vector4|Optional|
|__Offset__|System.Single|Optional|
|__AddOriginal__|System.Single|Optional|
|__ApplyMaskToAlpha__|System.Single|Optional|
|__MaskContrast__|System.Single|Optional|
|__MaskOffset__|System.Single|Optional|
|__Image__|SharpDX.Direct3D11.Texture2D|Required|
|__Mask__|SharpDX.Direct3D11.Texture2D|Required|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
