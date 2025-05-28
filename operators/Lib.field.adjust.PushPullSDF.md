#  __PushPullSDF__
in [Lib.field.adjust](lib)

___

Makes the incoming SDF volumens thicker or thinner by pushes or pulls the surface by adding a constant value to the distance.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SdfField__ (ShaderGraphNodeRequired)|-|
|__AmountField__ (ShaderGraphNode)|Add additional scale field to simulate some kind of displacement.<BR/>This will break the Lipschitz continuity of your field and cause artifacs when raymarching.|
|__Amount__ (Single)|-|
|__StepScale__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
