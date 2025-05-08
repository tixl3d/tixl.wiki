#  __RepeatFieldAtPoints__
in [Lib.field.space](lib)

___

This operator is extreme slow especially when used with [RayMarching].
Max point count is interally clamped to 50 avoid GPU stalls. 

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNodeRequired)|-|
|__Points__ (BufferWithViewsRequired)|-|
|__K__ (Single)|-|
|__CombineMethod__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
