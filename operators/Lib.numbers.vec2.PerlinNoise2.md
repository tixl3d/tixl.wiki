#  __PerlinNoise2__
in [Lib.numbers.vec2](lib)

___

Generates a continuously and randomly changing value in the predefined range based on Perlin Noise / Gradient Noise.

Useful to create random looking animations e.g. flickering light, wind, fire, camshake, changing colors etc.

This creates PerlinNoise in 2 dimensions. See [PerlinNoise] and [PerlinNoise3] for Operators with less / more dimensions

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__OverrideTime__ (Single)|Input for a value to override the time|
|__Phase__ (Single)|-|
|__Frequency__ (Single)|Defines the frequency. A high frequency generates more variation per time unit.|
|__Octaves__ (Int32)|Defines the number of octaves or the level of detail and variation of the noise over time.|
|__AmplitudeXY__ (Vector2)|Multiplier for the intensity of the highest and lowest value split for each value|
|__Offset__ (Vector2)|-|
|__Amplitude__ (Single)|Multiplier for the intensity of the highest and lowest value.|
|__RangeMin__ (Vector2)|Defines the lowest value of the noise.|
|__RangeMax__ (Vector2)|Defines the highest value of the noise.|
|__BiasAndGain__ (Vector2)|Defines bias and gain, which can be used to weight the ranges (both in terms of time and intensity) in which the values are most likely to fluctuate|
|__Seed__ (Int32)|Defines the seed for the randomness. Two exactly identical copies of the operator with different seeds always create different results.|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Numerics.Vector2|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
