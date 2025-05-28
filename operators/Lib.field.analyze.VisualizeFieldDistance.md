#  __VisualizeFieldDistance__
in [Lib.field.analyze](lib)

___

Visualizes the distance a field by drawing a plane with contour lines.

This plane chan be rotated or moved through your field. This can be very useful to analyze and understand your field and inspecth the Lipschitz continuity and potential problems for [RaymarchSDF].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SdfField__ (ShaderGraphNodeRequired)|-|
|__Center__ (Vector3)|-|
|__Rotation__ (Vector3)|-|
|__Size__ (Vector2)|-|
|__LineColor__ (Vector4)|-|
|__Background__ (Vector4)|-|
|__EnableZTest__ (Boolean)|-|
|__EnableZWrite__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__DrawCommand__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
