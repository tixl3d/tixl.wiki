#  __DrawVaryingQuads__
in [lib.point.draw](lib)

___

Draws instances at Point-positions with the W-attribute driving properties like Color, Size and Offset; This can be especially useful in compbination with [CollectSpawnPoints].

See https://www.youtube.com/watch?v=J2Rqx3szSus.

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Color__|System.Numerics.Vector4||
|__Stretch__|System.Numerics.Vector2||
|__Offset__|System.Numerics.Vector2||
|__Size__|System.Single||
|__WSpeed__|System.Single||
|__ApplyPointOrientation__|System.Boolean||
|__Rotate__|System.Single||
|__RotateAxis__|System.Numerics.Vector3||
|__Texture___|SharpDX.Direct3D11.Texture2D||
|__BlendMod__|System.Int32||
|__EnableDepthWrite__|System.Boolean||
|__Gradient__|T3.Core.DataTypes.Gradient||
|__Scale__|T3.Core.Animation.Curve||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
