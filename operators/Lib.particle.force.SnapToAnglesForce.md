#  __SnapToAnglesForce__
in [Lib.particle.force](lib)

___

Slowly align particle velocity with repeated angle steps on the xy-plane. 

It works well when combined with [TurbulenceForce] and [PointTrail].

Note: This will have no effect if the particles have no default velocity or only along the z-axis.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Amount__ (Single)|-|
|__AngleCount__ (Single)|-|
|__VariationThreshold__ (Single)|How frequently random rotations occur: 0 never. 1 always.|
|__Variation__ (Single)|If a random threshold is exceeded, define the amount of random rotation the particle will do.|
|__KeepPlanar__ (Single)|A factor that will keep the particle velocity planar to the camera.<BR/>This might be useful to emphasize the angled direction if camera rotation changes.|
|__Twist__ (Single)|A twist angle that is applied every frame. Might lead to unpredictable but interesting effects.|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
