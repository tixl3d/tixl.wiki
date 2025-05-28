#  __CappedTorusSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural torus field with which can be capped (with rounded edges).
It can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].
Also known as Cube SDF.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField] , [TransformField] , [PolarRepeat] and more.

Similar nodes: [BoxSDF], [ChainLinkSDF], [FractalSDF].

To use a Mesh made of polygons refer to [TorusMesh].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__Fill__ (Single)|Defines which part of the torus is capped.<BR/>0.930 = the torus is completely capped<BR/>3.218 = the torus is uncapped|
|__Radius__ (Single)|Defines the size of the ring|
|__Thickness__ (Single)|Defines the thickness of the ring|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
