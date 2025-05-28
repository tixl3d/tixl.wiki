#  __RepeatFieldAtPoints__
in [Lib.field.space](lib)

___

Repeats the incoming field at the connected points.
Warning: This operator is extremely slow especially when used with [RayMarchField].
Therefore the maximum point count is currently clamped at 50 to avoid GPU stalls.

It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Similar nodes: [RepeatWithMirror], [PolarRepeat].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input for the field.
And it needs a [Point], [Radialpoints], [SpherePoints] or simlar to define where the field is to be repeated.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNodeRequired)|SDF input|
|__Points__ (BufferWithViewsRequired)|Points input|
|__K__ (Single)|Value that changes the transitions between the field objects depending on the Combine Method|
|__CombineMethod__ (Int32)|Defines if and how the repeated field objects behave when they intersect|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
