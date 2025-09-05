#  __TorusSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural torus field which can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].
Also known as: Donut SDF

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField], [TransformField], [PolarRepeat], and more.

Similar nodes: [BoxSDF], [ChainLinkSDF], [FractalSDF].

To use a Mesh made of polygons refer to [TorusMesh].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__Radius__ (Single)|Defines the main radius of the Torus|
|__Thickness__ (Single)|Defines the thickness of the Torus|
|__Axis__ (Int32)|Defines the axis along which the field is aligned|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
