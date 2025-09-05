#  __CollisionForce__
in [Lib.particle.force](lib)

___

A simple simulation of sphere collision between points. The radius of the points is defined on emit by the [ParticleSystem]'s PointRadiusW factor.

Some recommendations:
1. Try to increase the radius (either by increasing the emit points W attribute or the radius factor) and adjust the [DrawPoints] radius accordingly.
2. Try to increase [ParticleSystem] damping.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__CellSize__ (Single)|-|
|__Bounciness__ (Single)|-|
|__Attraction__ (Single)|-|
|__IsEnabled__ (Boolean)|-|
|__AttractionDecay__ (Single)|-|
|__CollistionResolve__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
