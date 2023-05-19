#  __CustomPointShader__
in [lib.point.modify](lib)

___

A very fast method of writing simple compute shaders to manipulate the connected points.

Each point has the following properties:

p.Position  //as float3
p.Rotation // as quaternion
p.W  //for scaling and other effects

The following float values are initialized:

i - index of the point
f - a normalized float value of the index 0 ... 1




___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__ShaderCode__|System.String||
|__Points__|T3.Core.DataTypes.BufferWithViews|Required|
|__Center__|System.Numerics.Vector3||
|__A__|System.Single||
|__B__|System.Single||
|__C__|System.Single||
|__D__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
