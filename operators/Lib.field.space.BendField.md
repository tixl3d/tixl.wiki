#  __BendField__
in [Lib.field.space](lib)

___

Bends / curves the incoming field along the given axis.
This works best for small source volumes within a limited unit range.
It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Similar nodes: [ReflectField], [RepeatWithMirror], [TwistField].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNode)|-|
|__Axis__ (Int32)|Defines the axis along which the field is bent<BR/>(If changing this value has no effect, any other value must be changed to bring the change into effect)|
|__Amount__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
