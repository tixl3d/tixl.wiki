#  __NoiseDisplaceSDF__
in [Lib.field.adjust](lib)

___

Displaces the distance of an SDF with a Perlin-like noise offset.

NOTE: this operator will break the Lipschitz continuity of your field and will cause artifacts when raymarching.
It's sometimes possible to reduce some of these artifacts by reducing the step size for raymarching.

Please check the Additional documentation in [RaymarchSdf]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputField__ (ShaderGraphNodeRequired)|-|
|__Amount__ (Single)|Amount of the displacement.|
|__Scale__ (Single)|The scale of the noise field.|
|__Offset__ (Vector3)|Offset to the noise field. Try to animate this with [AnimVec3].|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.ShaderGraphNode|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
