#  __CapsuleLineSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural capsule field by connecting two points.
It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField] , [TransformField] , [PolarRepeat] and more.

Similar nodes: [CapsuleSDF], [ChainLinkSDF], [FractalSDF].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__StartingPoint__ (Vector3)|Transforms the center of the starting point|
|__EndPoint__ (Vector3)|Transforms the center of the end point|
|__Thickness__ (Single)|Defines the thickness of the capsule|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
