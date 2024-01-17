#  __Damp__
in [lib.math.float](lib)

___

Damps (i.e., smooths or filters) an incoming value with the following methods: Linear interpolation: Damping 0 -> instant ... 1 -> value frozen / Target will never be reached. Spring Damp: Uses a "critically damped spring" that will provide a very smooth interpolation that will never overshoot. The ideal damping value depends on your value range (lower spring for very large changes in value). The spring damp method is also used by Unity's SmoothDamp method. Have a look at the example.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Value__ (SingleRequired)|-|
|__Damping__ (Single)|-|
|__Method__ (Int32)|-|
|__UseAppRunTime__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
