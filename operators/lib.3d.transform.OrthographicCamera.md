#  __OrthographicCamera__
in [lib.3d.transform](lib)

___

Set an orthographic project matrix for the operators following further down (I.e. to the left).

Note that this projection uses a special z-buffer depth that might be incompatible with other operators like [DepthBufferAsGrayScale]

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Command__|T3.Core.DataTypes.Command|Required|
|__Position__|System.Numerics.Vector3||
|__Target__|System.Numerics.Vector3||
|__Up__|System.Numerics.Vector3||
|__Roll__|System.Single||
|__NearFarClip__|System.Numerics.Vector2||
|__Size__|System.Numerics.Vector2||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
