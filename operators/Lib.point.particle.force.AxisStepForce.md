#  __AxisStepForce__
in [Lib.point.particle.force](lib)

___

A force for the [ParticleSystem] that applies random accelerations toward an axis direction. This can lead to interesting results in motion design. If ApplyTrigger is true, a random selection ratio of particles is chosen and accelerated.

Use the following options:

- AxisDistribution to control the frequency of XYZ axis selection.
- AddOriginalVelocity to control whether the original acceleration is replaced or mixed in.
- Set Seed to a value greater than 0 to control randomness. If it's set to 0, the current frame number is used as the random seed.

Please note that the RotationAxis space may depend on the [ParticleSystem.OrientTowardsVelocity] parameter. You can also try combining this effect with [ParticleSystem.Damp] for enhanced results.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ApplyTrigger__ (Boolean)|-|
|__Strength__ (Single)|-|
|__RandomizeStrength__ (Single)|-|
|__SelectRatio__ (Single)|-|
|__AxisDistribution__ (Vector3)|-|
|__AddOriginalVelocity__ (Single)|-|
|__StrengthDistribution__ (Vector3)|-|
|__AxisSpace__ (Int32)|-|
|__Seed__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
