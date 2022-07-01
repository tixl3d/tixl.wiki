#  __GrowStrains__
in [lib.point.sim](lib)

___

Uses CollectedSpawnPoints and lines to animate W
as weights moving across the strain with the age of 
the spawn point.

We use a look-up texture that defines the growth 
progression as follows:

- Age from left (birth) to right (death)
- Strain-Length from bottom (root / spawn position) to top.
- R - Width
- G - Noise amount
- B - Twist


___

## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews||
|__GTargets__|T3.Core.DataTypes.BufferWithViews||
|__Variation__|System.Single||
|__NoiseAmount__|System.Single||
|__Frequency__|System.Single||
|__NoisePhase__|System.Single||
|__NoiseDistribution__|System.Numerics.Vector3||
|__NoiseRotationLookUp__|System.Single||
|__Length__|System.Single||
|__Width__|System.Single||
|__NoiseDensity__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
