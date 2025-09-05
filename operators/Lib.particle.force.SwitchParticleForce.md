#  __SwitchParticleForce__
in [Lib.particle.force](lib)

___

Switches between connected forces for the ParticleSystem. Can be used to switch between forces or deactivate all.
The index starts with 0 for the first input and will wrap on values exceeding the count of connected inputs.

Tip: 
- use index -1 to activate none (i.e. disable all)
- use index -2 to activate all

Is used with [ParticleSystem] and any force such as [AxisStepForce], [TurbulenceForce] etc.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Input__ (ParticleSystemRequired)|-|
|__Index__ (Int32)|Defines which of the incoming Forces is active<BR/>-1 disables all forces<BR/>-2 activates all forces|
## Outputs
|Name|Type|
|----|---|
|__Selected__|T3.Core.DataTypes.ParticleSystem|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
