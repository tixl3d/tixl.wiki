#  __ParticleSystem__
in [Lib.point.particle](lib)

___

Emits particles on emit points and applies the connected forces.

Please check the howto linked below [HowToUseParticles].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__EmitPoints__ (BufferWithViewsRequired)|Input for GPoints|
|__Emit__ (Boolean)|Enables emitting of the connected emit points. <BR/><BR/>Tip: For simulations of a fixed number of emitted points, you can set the MaxPointCount to -1 and use [Once] or [Trigger] to only trigger an initial emit burst.|
|__Reset__ (Boolean)|Clears all emitted points.<BR/><BR/>Tip: You can connect [HasTimeChanged] the clean up on rewind or looping. |
|__Update__ (Boolean)|-|
|__MaxParticleCount__ (Int32)|The length of the cycle buffer holding the simulated particles. Depending of the number of emitted particles it defines the maximum possible particle lifetime.<BR/><BR/>If set to -1 it will use the count of emit points.|
|__InitialVelocity__ (Single)|An initial velocity that is set for emitted particles along their z-axis.|
|__RadiusFromW__ (Single)|Some of the forces uses the partcile radius for collision calcuation. The radius is set on emit time by the emit point W attribute and the RadiusFromW factor.<BR/>For consistency we aligned that factor with the default point size for [DrawPoints] which renders points with a radius of 1/100 units..|
|__EmitMode__ (Int32)|This will effect how particles are inserted into the particle-buffer. This order will have an effect when drawing with lines.<BR/>Note that switching this setting might require to reset the system.|
|__LifeTime__ (Single)|The lifetime of particles in bars (depending on the current BPM rate).<BR/>A negative setting will compute the maximum lifetime from the MaxParticleCount and the number of currently emitted particles.<BR/>This will lead to flickering if changing the emit count during playback.|
|__Speed__ (Single)|The simulation speed. If set to 0 the simulation will be paused.<BR/>Negative simulation speed can shortly look like rewinding but the simulation will quickly become inconsistent.|
|__OrientTowardsVelocity__ (Single)|Rotates the particles in relation to their velocity|
|__Drag__ (Single)|A drag factor applied per simulation step. This can be useful for stabilizing simulations where forces insert too much energy (I.e. particle velocity) into the system.|
|__SetWTo__ (Int32)|Can be used for custimizing the rendering of the particles.<BR/><BR/>Note that many operators like [DrawPoints] use the W attribute to control the size of the points.<BR/>With other operators like [DrawBillboards] you can use the W parameter to colorize particles over their lifetime.<BR/><BR/>Keep Original W -> no change<BR/>Particle Age -> Normalized age between 0 ... 1<BR/>Velocity -> A representation of the particle's velocity.|
|__ParticleForces__ (ParticleSystemRequired)|Input for Forces or [SwitchParticleForce]|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
