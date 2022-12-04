#  __DrawQuads__
in [lib.point.draw](lib)

___

Draws 3d rotated quads at point positions.

This can be useful for drawing oriented sprite like shapes.
Please note that the oriention is to aligned towards the camera. 

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__GPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Color__|System.Numerics.Vector4||
|__Stretch__|System.Numerics.Vector2||
|__Offset__|System.Numerics.Vector2||
|__Size__|System.Single||
|__UseWForSize__|System.Single||
|__Rotate__|System.Single||
|__RotateAxis__|System.Numerics.Vector3||
|__TextureCells__|SharpDX.Size2||
|__Texture___|SharpDX.Direct3D11.Texture2D||
|__BlendMod__|System.Int32||
|__EnableDepthWrite__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
