#  __SSAO__
in [Lib.render.postfx](lib)

___

Adds a Screen Space Ambient Occlusion (SSAO) effect to a 3D rendered scene.

With this effect, a shading layer can be added in estimates how much a point or surface in the scene is exposed to ambient light.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__DepthBuffer__ (Texture2DRequired)|-|
|__NearFarRange__ (Vector2)|Defines the range of the scene that the effect is applied to.|
|__NearFarClip__ (Vector2)|Sets the Near and Far clipping.|
|__Color__ (Vector4)|Selects the color which is applied to the parts of the image that are darkened.|
|__BoostShadows__ (Vector2)|The first setting controls the bias shifting the whole effect.<BR/>The second setting boosts the darker areas.|
|__Passes__ (Single)|Controls the fidelity of the effect.<BR/>Higher numbers create smoother results at the cost of rendering speed.|
|__Size__ (Single)|Increases or decreases the size of the areas which are darkened.|
|__MixOriginal__ (Single)|Controls how much the original image is mixed into the result.|
|__MultiplyOriginal__ (Single)|Controls how much the original image is multiplied with the result.|
|__NoiseOffset__ (Vector2)|Offsets the noise effect.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|
|__DepthBuffer2__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
