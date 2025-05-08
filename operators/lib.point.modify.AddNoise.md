#  __AddNoise__
in [Lib.point.modify](lib)

___

Creates a new buffer by resampling the connected points. This can be useful for increasing resolution or smoothing out hard edges.

Also see [SimNoiseOffset] and [TurbulenceForce]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Strength__ (Single)|Defines the total intensity of the random movements.|
|__StrengthFactor__ (Int32)|-|
|__Frequency__ (Single)|Defines the frequency, i.e. how fast the points move.|
|__Phase__ (Single)|Defines the phase of the noise and can be animated with a [Value], e.g. using [Time].|
|__Variation__ (Single)|Adds more variance and detail to the noise.|
|__AmountDistribution__ (Vector3)|Multiplier for the individual axes to amplify / attenuate the noise in certain directions.|
|__RotationLookupDistance__ (Single)|Defines the rotation lookup distance|
|__NoiseOffset__ (Vector3)|Shifts the noise per axis.|
|__UseWAsWeight__ (Single)|Defines whether particles are more or less affected by noise depending on the W value.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
