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
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Optional|
|__GTargets__|T3.Core.DataTypes.BufferWithViews|Optional|
|__Variation__|System.Single|Optional|
|__NoiseAmount__|System.Single|Optional|
|__Frequency__|System.Single|Optional|
|__NoisePhase__|System.Single|Optional|
|__NoiseDistribution__|System.Numerics.Vector3|Optional|
|__NoiseRotationLookUp__|System.Single|Optional|
|__Length__|System.Single|Optional|
|__Width__|System.Single|Optional|
|__NoiseDensity__|System.Single|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
