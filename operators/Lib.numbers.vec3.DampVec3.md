#  __DampVec3__
in [Lib.numbers.vec3](lib)

___

Damps (i.e. smoothens or filters) an incoming float value.

Other damping functions: [Damp], [DampAngle], [DampVec2] and [DampFloatList].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Value__ (Vector3)|Input value to be dampened.<BR/>|
|__Damping__ (Single)|Amount of damping to apply.<BR/>The ideal setting for this depends on the range of the input values: Generally, lower damping works better with very large changes in value.|
|__Method__ (Int32)|LinearInterpolation: Linear interpolate between the current and target value by the damping amount. Set Damping to 0 for no damping, and to 1 to freeze the current value (and never reach the target).<BR/><BR/>DampedSpring: Uses a "critically damped spring" to provide very smooth interpolation that will never overshoot. For reference, this method is used by Unity's SmoothDamp method.|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Numerics.Vector3|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
