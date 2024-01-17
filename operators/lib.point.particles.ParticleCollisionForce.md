#  __ParticleCollisionForce__
in [lib.point.particles](lib)

___

A simple similation of sphere collision between points. The radius of the points is the defined on emit by the [ParticleSystem]'s PointRadiusW factor.

Some recommendation:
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

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
