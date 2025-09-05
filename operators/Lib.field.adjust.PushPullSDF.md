#  __PushPullSDF__
in [Lib.field.adjust](lib)

___

Makes the incoming SDF volumes thicker or thinner by pushing or pulling the surface by adding a constant value to the distance.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SdfField__ (ShaderGraphNodeRequired)|-|
|__AmountField__ (ShaderGraphNode)|Add additional scale field to simulate some kind of displacement.<BR/>This will break the Lipschitz continuity of your field and cause artifacts when raymarching.|
|__Amount__ (Single)|-|
|__StepScale__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
