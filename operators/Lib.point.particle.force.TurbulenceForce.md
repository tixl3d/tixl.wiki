#  __TurbulenceForce__
in [Lib.point.particle.force](lib)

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
|__AmountDistribution__ (Vector3)|Multiplier for the individual axes to amplify / attenuate the noise in certain directions.|
|__UseCurlNoise__ (Boolean)|Switches back and forth between different noise variants|
|__ShowGizmo__ (GizmoVisibility)|Defines whether and how a helper gizmo should be visible in the output window.|
|__AmountFromVelocity__ (Single)|Defines whether the particles with more momentum should be more affected by the noise.|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
