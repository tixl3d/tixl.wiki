#  __DrawBillboards__
in [lib.point.draw](lib)

___

Draws points as animated camera aligned sprites. 
The point's .W attributes control the lookup within the "animation" tracks for color and size.

This can be used for particle like animations or to generate procedural designs.


___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Color__|System.Numerics.Vector4||
|__Stretch__|System.Numerics.Vector2||
|__Scale__|System.Single||
|__ScaleRandomly__|System.Single||
|__ApplyPointOrientation__|System.Int32||
|__Rotate__|System.Single||
|__RotateRandomly__|System.Single||
|__BlendMod__|System.Int32||
|__EnableDepthWrite__|System.Boolean||
|__WSpeed__|System.Single||
|__GradientForW__|T3.Core.DataTypes.Gradient||
|__ScaleForW__|T3.Core.DataTypes.Curve||
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Texture___|SharpDX.Direct3D11.Texture2D|Relevant|
|__AlphaCut__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
