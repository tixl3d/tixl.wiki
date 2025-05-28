#  __WorleyNoise__
in [Lib.image.generate.noise](lib)

___

Also called Voronoi noise and cellular noise.
It allows to create nice textures, from organic to science fiction spaceship hull. 

It has various methods like:
* Manhattan Worley
* Chebyshev Worley

Combine it with [Steps] or / and [DetectEdges] for example. 

Available Noise Ops [WorleyNoise] [FractalNoise] [ShardNoise]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2D)|-|
|__TextureBlend__ (Single)|-|
|__ColorA__ (Vector4)|-|
|__ColorB__ (Vector4)|-|
|__Scale__ (Single)|-|
|__Stretch__ (Vector2)|-|
|__Offset__ (Vector2)|-|
|__Phase__ (Single)|-|
|__Randomness__ (Single)|-|
|__Clamping__ (Vector2)|-|
|__GainAndBias__ (Vector2)|-|
|__Method__ (Int32)|-|
|__Resolution__ (Int2)|-|
|__GenerateMips__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
