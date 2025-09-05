#  __BoxSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural box field with rounded edges which can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].
Also known as Cube SDF.

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField], [TransformField], [PolarRepeat] and more.

Similar nodes: [CylinderSDF], [ChainLinkSDF], [FractalSDF], [OctahedronSDF].

To use a Mesh made of polygons refer to [CubeMesh].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__Size__ (Vector3)|Defines the size of the box<BR/>x = width<BR/>y = height<BR/>z = depth|
|__UniformScale__ (Single)|Scales the box uniformly in all directions|
|__EdgeRadius__ (Single)|Defines how much the edge is rounded / beveled|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
