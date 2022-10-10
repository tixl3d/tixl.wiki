#  __PointSimulation__
in [lib.point.sim](lib)

___

Creates a simulation buffer for applying simulation like force fields, curl noise or flocking simulation. It initially creates a copy of the connected source point buffer. You can then reset to this initial state or constantly blend towards this original state. This can be very helpful to “mix in” a valid state and thus keeping a simulation under control.

The mix in factor controls how much of the original state is being restored:

- 0 the simulation runs completely free
- 0.03 a small percentage is constantly mixed into the simulation thus avoid too extreme deviations
- 1 is equivalent of resetting to the source.


For experimental effects you can use mix values exceeding the range between 0 and 1.

also see: [SimulateBoidsExample], [HowToUsePoints]

___

## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__MixOriginal__|System.Single||
|__Reset__|System.Boolean||
|__Update__|System.Boolean||
|__MinCapacity__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
