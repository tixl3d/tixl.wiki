#  __RepeatWithMirror__
in [Lib.field.space](lib)

___

Infinitely mirrors and repeats the incoming field along the defined axis.
Similar node: [RepeatFieldLimit], [RepeatField3]

It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Other nodes: [RepeatWithMirror], [PolarRepeat], [TwistField].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNode)|-|
|__Axis__ (Int32)|Defines along which axis the field is to be repeated|
|__Size__ (Single)|Defines the size of the gaps between the repetition|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
