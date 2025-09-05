#  __MoveToSDF__
in [Lib.point.modify](lib)

___

Moves points to the nearest SDF surface.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|The original points.|
|__Field__ (ShaderGraphNodeRequired)|The SDF field providing the distance.|
|__Amount__ (Single)|The factor how much the of the effect is applied.<BR/>This can also be negative to move points away from the surface.|
|__MaxSteps__ (Int32)|The maximum number of steps for marching the field.<BR/>The max is clamped internally to 100.|
|__MinDistance__ (Single)|The distance at which the raymarching is stopped.|
|__NormalSamplingDistance__ (Single)|We have to rely on the field's gradient to estimate step direction.<BR/>Depending on the provided field, increasing this distance "blurs" the field and thus helps with local inconsistencies.|
|__StepDistanceFactor__ (Single)|We have to rely on the field's gradient to estimate the marching directions.<BR/>This factor is applied on the distance field steps and can help with fields that don't have a constant Lipschitz property.|
|__WriteDistanceMode__ (Int32)|Allows to store the distance to the SDF in one of the FX attributes. This might be useful in combinations with [RepeatAtPoints].|
|__SetOrientation__ (Boolean)|Apply the SDF normal direction as new point orientation.<BR/>This uses an up vector and might be prone to instabilities.|
|__AmountFactor__ (Int32)|-|
|__SetColor__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result2__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
