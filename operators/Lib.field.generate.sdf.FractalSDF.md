#  __FractalSDF__
in [Lib.field.generate.sdf](lib)

___

Generates a procedural MandelBox field which can be rendered with [RaymarchField] and visualized with [VisualizeFieldDistance].

For a simple and interactive tutorial on the TiXL rendering pipeline, see [HowToRaymarchField].

It can be modified with [BendField] , [TransformField] , [PolarRepeat] and more.

Similar nodes: [BoxSDF], [CapsuleLineSDF], [FractalSDF].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Scale__ (Single)|The overall detail of the fractal.|
|__Minrad__ (Single)|The complexity of the fractal.|
|__Clamping__ (Vector3)|An internal parameter that shapes the fractal.<BR/>The x and y components only have an effect with a z-compent > 0.|
|__Increment__ (Vector3)|And additional parameter to manipulate the fractal.|
|__Fold__ (Vector2)|-|
|__Iterations__ (Int32)|The quality and complexity of the fractal greatly depends on the number of iterations. So does the performance.<BR/><BR/>Iterations above 10 might not be able to raymarch in 1080p.|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
