#  __CylinderSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural cylinder field with rounded edges which can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField] , [TransformField] , [PolarRepeat] and more.

Similar nodes: [BoxSDF], [ChainLinkSDF], [FractalSDF].

To use a Mesh made of polygons refer to [CylinderMesh].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Center__ (Vector3)|Transforms the center of the object|
|__Radius__ (Single)|Defines the thickness / radius of the cylinder|
|__Height__ (Single)|Defines the height of the cylinder|
|__Rounding__ (Single)|Defines how much the edge of the cylinder is rounded / beveled|
|__Axis__ (Int32)|Defines the axis along which the field is aligned|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
