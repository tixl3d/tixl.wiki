#  __GrowStrains__
in [Lib.point.sim.experimental](lib)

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

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViews)|-|
|__GTargets__ (BufferWithViews)|-|
|__Variation__ (Single)|-|
|__NoiseAmount__ (Single)|-|
|__Frequency__ (Single)|-|
|__NoisePhase__ (Single)|-|
|__NoiseDistribution__ (Vector3)|-|
|__NoiseRotationLookUp__ (Single)|-|
|__Length__ (Single)|-|
|__Width__ (Single)|-|
|__NoiseDensity__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
