#  __ReflectField__
in [Lib.field.space](lib)

___

Folds / kinks / reflects the incoming field through a plane.
It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

Similar nodes: [BendField], [PolarRepeat], [TwistField].

It needs an incoming field like [BoxSDF], [ChainLinkSDF], [FractalSDF] as an input.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNode)|-|
|__PlaneNormal__ (Vector3)|Defines the rotation of the plane which reflects the incoming field|
|__Offset__ (Single)|Moves / transforms the position of the reflection plane|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
