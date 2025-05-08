#  __PointSimulation__
in [Lib.point.sim](lib)

___

Creates a simulation buffer for applying simulation-like force fields, curl noise, or flocking simulation. 

It initially creates a copy of the connected source point buffer. You can then reset to this initial state or constantly blend towards this original state. This can be very helpful to "mix in" a valid state and thus keep a simulation under control.

Although the operators in the namespace lib.point.sim are optimized to apply modifications onto this "simulated" buffer, the [ParticleSystem] provides a more convenient setup for this.

Also see: [SimulateBoidsExample], [HowToUsePoints].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|-|
|__MixOriginal__ (Single)|Controls how much of the original state is being restored:<BR/><BR/>- 0: The simulation runs completely free.<BR/>- 0.03: A small percentage is constantly mixed into the simulation, thus avoiding too extreme deviations.<BR/>- 1: Equivalent to resetting to the source.<BR/><BR/>For experimental effects, you can use mix values exceeding the range between 0 and 1.|
|__Reset__ (Boolean)|Completely restores the buffer with the input buffer. This is equivilant to setting MixRate to 1.<BR/>|
|__Update__ (Boolean)|Restore input buffer with the MixRate.|
|__MinCapacity__ (Int32)|If the size of the input buffer changes, the simulation will start from scratch.<BR/>Setting this optional initial size will only reset the simulation if the new input buffer exceeds the reserved size.|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
