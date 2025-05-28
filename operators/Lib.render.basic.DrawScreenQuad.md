#  __DrawScreenQuad__
in [Lib.render.basic](lib)

___

Renders a rectangle that is locked to the cameraview and automatically adjusts to the right image aspect ratio.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2DRelevant)|-|
|__Color__ (Vector4)|Selects a color which will be multiplied with the incoming image.|
|__Width__ (Single)|Multiplier for Width|
|__Height__ (Single)|Multiplier for Height|
|__BlendMode__ (Int32)|Selects the Blendmode|
|__EnableDepthTest__ (Boolean)|This defines whether the Quad covers itself or is covered by or covers other meshes.|
|__EnableDepthWrite__ (Boolean)|This defines whether the Quad covers itself or is covered by or covers other meshes.|
|__Position__ (Vector2)|Manipulates the position of the Quad<BR/>X = Right / Left<BR/>Y = Up / Down|
|__Filter__ (Filter)|Selects which Filter is used for rendering the incoming texture|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
