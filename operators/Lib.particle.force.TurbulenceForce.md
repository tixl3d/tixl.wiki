#  __TurbulenceForce__
in [Lib.particle.force](lib)

___

Adds a turbulence force to a Particle Simulation.

Also see [SimNoiseOffset] and [AddNoise]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Amount__ (Single)|Defines the total intensity of the random movements.|
|__Frequency__ (Single)|Defines the frequency, i.e. how fast the points move.|
|__Phase__ (Single)|Defines the phase of the noise and can be animated with a [Value], e.g. using [Time].|
|__Variation__ (Single)|Adds more variance and detail to the noise.|
|__AmountFromVelocity__ (Single)|Defines whether the particles with more momentum should be more affected by the noise.|
|__ValueField__ (ShaderGraphNode)|-|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
