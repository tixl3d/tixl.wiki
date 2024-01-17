#  __FractalNoise__
in [lib.img.generate](lib)

___

Generates animated 2D Perlin noise. 

NOTE: The legacy version is very resource-intensive at higher resolutions and might not run in real-time at 1080p.
The OpenSimplex is a faster implementation from 'https://www.shadertoy.com/view/ttdGR8'.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__PixelShaderPath__ (String)|-|
|__ColorA__ (Vector4)|-|
|__ColorB__ (Vector4)|-|
|__Offset__ (Vector2)|-|
|__Stretch__ (Vector2)|-|
|__Scale__ (Single)|-|
|__Phase__ (Single)|-|
|__Bias__ (Single)|-|
|__Resolution__ (Int2)|-|
|__WarpOffset__ (Vector3)|-|
|__Iterations__ (Int32)|-|
|__Method__ (Int32)|-|
|__GenerateMips__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
