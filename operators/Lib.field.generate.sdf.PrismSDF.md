#  __PrismSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a prism SDF (i.e. an n-sided cylinder).

NOTE: the triangular prism does not support rounding.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__Radius__ (Single)|Defines the size|
|__Length__ (Single)|Defines the height|
|__EdgeRadius__ (Single)|Defines the smoothness of the edge|
|__Sides__ (Int32)|Switches between a 3-sided and 6-sided Prism <BR/>(If changing this value has no effect, any other value must be changed to bring the change into effect)|
|__Axis__ (Int32)|Defines the axis along which the field is aligned|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
