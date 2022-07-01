#  __DrawBillboards__
in [lib.point.draw](lib)

___

Draws points as animated camera aligned sprites. 
The point's .W attributes control the lookup within the "animation" tracks for color and size.

This can be used for particle like animations or to generate procedural designs.


___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Color__|System.Numerics.Vector4|Optional|
|__Stretch__|System.Numerics.Vector2|Optional|
|__Scale__|System.Single|Optional|
|__ScaleRandomly__|System.Single|Optional|
|__ApplyPointOrientation__|System.Int32|Optional|
|__Rotate__|System.Single|Optional|
|__RotateRandomly__|System.Single|Optional|
|__BlendMod__|System.Int32|Optional|
|__EnableDepthWrite__|System.Boolean|Optional|
|__WSpeed__|System.Single|Optional|
|__GradientForW__|T3.Core.DataTypes.Gradient|Optional|
|__ScaleForW__|T3.Core.Animation.Curve|Optional|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Texture___|SharpDX.Direct3D11.Texture2D|Relevant|
|__AlphaCut__|System.Single|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
