#  __RepeatPolar__
in [Lib.field.space](lib)

___

Mirrors and rotates the incoming field in the desired number around a central axis.

It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Similar nodes: [ReflectField], [RepeatWithMirror], [TwistField].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNode)|-|
|__Axis__ (Int32)|Defines the axis along which the field is aligned<BR/>(If changing this value has no effect, any other value must be changed to bring the change into effect)|
|__Repetitions__ (Single)|Defines how often the incoming object is repeated|
|__Offset__ (Single)|Rotates the field around its own axis|
|__Mirror__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
