#  __FieldVolumeForce__
in [Lib.particle.force](lib)

___

Allows the use of a signed distance field as a force to manipulate a particle system.

Works as an input for [ParticleSystem].
Needs an SDF like [CylinderSDF], [SphereSDF] in order to work.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Field__ (ShaderGraphNodeRequired)|-|
|__Amount__ (Single)|-|
|__Attraction__ (Single)|-|
|__AttractionDecay__ (Single)|-|
|__Repulsion__ (Single)|-|
|__Bounciness__ (Single)|-|
|__RandomizeBounce__ (Single)|-|
|__RandomizeReflection__ (Single)|-|
|__InvertVolume__ (Boolean)|-|
|__NormalSamplingDistance__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
