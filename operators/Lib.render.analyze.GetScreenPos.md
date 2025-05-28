#  __GetScreenPos__
in [Lib.render.analyze](lib)

___

Returns the given position in screen space coordinates.

This can be useful to attach labels or annotations to objects rendered by a camera.

Please checkout the example.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__LocalPosition__ (Vector3)|Optional offset to the converted position|
|__SetDepthToZero__ (Boolean)|Sets the z-component of the view space coordinate to z. <BR/>In most case, this is what you want for using directly as screen space position.|
## Outputs
|Name|Type|
|----|---|
|__UpdateCommand__|T3.Core.DataTypes.Command|
|__Position__|System.Numerics.Vector3|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
