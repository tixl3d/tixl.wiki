#  __TwistField__
in [Lib.field.space](lib)

___

Twists the input field along the given axis.
This works best for small source volumes within unit range.

It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Other nodes: [RepeatWithMirror], [PolarRepeat], [ReflectField].

It needs an incoming field like [BoxSDF], [SphereSDF], [TorusSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].




___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNodeRequired)|-|
|__Amount__ (Single)|Defines the amount of twisting|
|__Axis__ (Int32)|Defines the axis around which the field is to be warped|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
