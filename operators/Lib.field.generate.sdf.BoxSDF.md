#  __BoxSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural cylinder field with rounded edges which can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].
Also known as Cube SDF.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField] , [TransformField] , [PolarRepeat] and more.

Similar nodes: [BoxSDF], [ChainLinkSDF], [FractalSDF].

To use a Mesh made of polygons refer to [CubeMesh].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__Size__ (Vector3)|Defines the size of the box<BR/>x = width<BR/>y = height<BR/>z = depth|
|__EdgeRadius__ (Single)|Defines how much the edge is rounded / beveled|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
