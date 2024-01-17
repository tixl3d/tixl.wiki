#  __ParticleSystem__
in [lib.point.particles](lib)

___

Emits particles on emit points and applies the connected forces.

Some of the forces uses the partcile radius for collision calcuation. The radius is set on emit time by the emit point W attribute and the RadiusFromW factor.
For consistency we aligned that factor with the default point size for [DrawPoints] which renders points with a radius of 1/100 units..



Please check the howto linked below [HowToUseParticles].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__EmitPoints__ (BufferWithViewsRequired)|-|
|__Emit__ (Boolean)|-|
|__Reset__ (Boolean)|-|
|__MaxParticleCount__ (Int32)|-|
|__InitialVelocity__ (Single)|-|
|__RadiusFromW__ (Single)|-|
|__Speed__ (Single)|-|
|__OrientTowardsVelocity__ (Single)|-|
|__Drag__ (Single)|-|
|__AgingRate__ (Single)|-|
|__MaxAge__ (Single)|-|
|__SetWTo__ (Int32)|-|
|__ParticleEffects__ (ParticleSystemRelevant)|-|
|__EmitMode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
