#  __Damp__
in [lib.math.float](lib)

___

Damps (I.e. smooths or filters) an incoming value with the following methods:

Linear interpolation: 
Damping 0 → instant  ... 1 → value frozen / Target will never be reached

Spring Damp: 
- Uses a "critically damped spring" that will provide a very smooth interpolation that will never overshoot.
- The ideal damping value depends on your value range (lower spring for very large changes in value).

The spring damp method is also used by be Unity's SmoothDamp method.

Have look at the example.


___

## Outputs
| Name       | Type          |
| ---------- | ------------- |
| __Result__ | System.Single |
## Parameters
| Name              | Type           | Relevancy |
| ----------------- | -------------- | --------- |
| __Value__         | System.Single  | Required  |
| __Damping__       | System.Single  |           |
| __Method__        | System.Int32   |           |
| __UseAppRunTime__ | System.Boolean |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
