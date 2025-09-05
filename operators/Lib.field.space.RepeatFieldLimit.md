#  __RepeatFieldLimit__
in [Lib.field.space](lib)

___

Repeats the incoming field in the defined direction.
Similar nodes: [RepeatField3], [RepeatWithMirror]

It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Other nodes: [PolarRepeat], [TwistField].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNode)|-|
|__Axis__ (Int32)|Defines along which axis the field is to be repeated|
|__Size__ (Single)|Defines the size of the gaps between the repetitions|
|__Start__ (Single)|Defines how often the field is to be repeated in one direction along the axis|
|__Stop__ (Single)|Defines how often the field is to be repeated in the other direction along the axis|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
