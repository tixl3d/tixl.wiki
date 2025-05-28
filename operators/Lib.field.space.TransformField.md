#  __TransformField__
in [Lib.field.space](lib)

___

Transforms, rotates and scales the incoming field in 3D space.
Similar node with less options: [Translate]

It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Other nodes: [RepeatWithMirror], [PolarRepeat], [TwistField].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNodeRequired)|-|
|__Translation__ (Vector3)|Moves the incoming field<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)<BR/>|
|__Rotation__ (Vector3)|Rotates the incoming field around the following axes:<BR/><BR/>X: Horizontal axis<BR/>Y: Vertical axis<BR/>Z: Forward axis<BR/>|
|__Scale__ (Vector3)|Scales the incoming field in the following directions:<BR/><BR/>X: Width<BR/>Y: Height<BR/>Z: Depth<BR/>|
|__UniformScale__ (Single)|Uniformly scales the incoming field|
|__Shear__ (Vector3)|Shears the incoming field in the following directions:<BR/><BR/>X: Width<BR/>Y: Height<BR/>Z: Depth<BR/>|
|__Pivot__ (Vector3)|Moves the Pivot (center point) of the incoming field:<BR/><BR/>X (-left / +right) <BR/>Y (-down / + up) <BR/>Z (-forward/+backwards)<BR/><BR/>The Pivot Point determines the location of the incoming subgraph Gizmo. Transforming its location can make it easier to perform transformations around the position you want.<BR/>|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
