#  __FractalNoise__
in [lib.img.generate](lib)

___

Generates an animated 2d perlin noise. 

NOTE:  The legacy version is very expensive for higher resolution. and might not run in realtime in 1080p.

The OpenSimplex is a faster implementation from https://www.shadertoy.com/view/ttdGR8



___

## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__PixelShaderPath__|System.String||
|__ColorA__|System.Numerics.Vector4||
|__ColorB__|System.Numerics.Vector4||
|__Offset__|System.Numerics.Vector2||
|__Stretch__|System.Numerics.Vector2||
|__Scale__|System.Single||
|__Phase__|System.Single||
|__Bias__|System.Single||
|__Resolution__|SharpDX.Size2||
|__WarpOffset__|System.Numerics.Vector3||
|__Iterations__|System.Int32||
|__Method__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
