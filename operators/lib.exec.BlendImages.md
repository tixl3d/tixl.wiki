#  __BlendImages__
in [lib.exec](lib)

___

Blends the connected input images with cross-fading and using a float index.

Please note: this will lead to inconsistent behaviour if used with images of varying resolution unless you set an explicit resolution.

Also see: [PickTexture]




___

## Outputs
|Name|Type|
|----|---|
|__OutputImage__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__BlendFraction__|System.Single||
|__Input__|SharpDX.Direct3D11.Texture2D|Required|
|__Resolution__|SharpDX.Size2||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
