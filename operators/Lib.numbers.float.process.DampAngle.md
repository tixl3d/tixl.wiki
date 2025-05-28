#  __DampAngle__
in [Lib.numbers.float.process](lib)

___

Damps (i.e. smoothens or filters) an incoming float value. Avoids flips when jumping from 359 to 0 degrees.

Other damping functions: [Damp], [DampVec2], [DampVec3] and [DampFloatList].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Value__ (SingleRequired)|Input value to be dampened.|
|__Damping__ (Single)|Amount of damping to apply.<BR/>The ideal setting for this depends on the range of the input values: Generally, lower damping works better with very large changes in value.|
|__Method__ (Int32)|0: LinearInterpolation. Linear interpolate between the current and target value by the damping amount. Set Damping to 0 for no damping, and to 1 to freeze the current value (and never reach the target).<BR/><BR/>1: DampedSpring. Uses a "critically damped spring" to provide very smooth interpolation that will never overshoot. For reference, this method is used by Unity's SmoothDamp method.|
|__UseAppRunTime__ (Boolean)|Advanced setting. Checking this box will cause the damping calculations to use RunTime instead of FxTime for their timing. This means the damping shape/speed will not be affected by any changes you might make to playback speed (such as pausing or reversing the timeline).|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
