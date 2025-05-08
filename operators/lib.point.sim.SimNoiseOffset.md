#  __SimNoiseOffset__
in [Lib.point.sim](lib)

___

Adds Perlin curl noise to a point buffer. 

Note: Different from [AddNoise], this effect modifies the original buffer and is therefore not deterministic.
Also see [TurbulenceForce]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|-|
|__Amount__ (Single)|Defines the total intensity of the random movements.|
|__Frequency__ (Single)|Defines the frequency, i.e. how fast the points move.|
|__Phase__ (Single)|Defines the phase of the noise and can be animated with a [Value], e.g. using [Time].|
|__Variation__ (Single)|Adds more variance and detail to the noise.|
|__AmountDistribution__ (Vector3)|Multiplier for the individual axes to amplify / attenuate the noise in certain directions.|
|__RotLookupDistance__ (Single)|Defines the rotation lookup distance|
|__UseCurlNoise__ (Boolean)|Switches back and forth between different noise variants|
|__IsEnabled__ (Boolean)|Toggles the effect on / off|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
