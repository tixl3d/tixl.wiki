#  __RaymarchPoints__
in [Lib.field.use](lib)

___

Moves points along their Z-axis until they hit an SDF surface.

This can be used for visualizing raymarching or simlurate rays being reflected from an SDF surface.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Field__ (ShaderGraphNodeRequired)|-|
|__Points__ (BufferWithViewsRequired)|-|
|__MaxSteps__ (Int32)|-|
|__MinDistance__ (Single)|-|
|__StepDistanceFactor__ (Single)|-|
|__MaxReflectionCount__ (Int32)|-|
|__Mode__ (Int32)|-|
|__WriteDistanceTo__ (Int32)|-|
|__WriteStepCountTo__ (Int32)|-|
|__NormalSamplingDistance__ (Single)|-|
|__MaxDistance__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result2__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
