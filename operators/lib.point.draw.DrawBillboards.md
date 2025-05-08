#  __DrawBillboards__
in [Lib.point.draw](lib)

___

Draws points and billboards or quads. This operator is very flexible and allows for a wide spectrum of effects.

Its parameters are grouped into different sections for various aspects of variations.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|Input for GPoints|
|__Scale__ (Single)|The overall scale of the drawn sprites.|
|__Stretch__ (Vector2)|Non-uniformly scales the billboards<BR/>X = Width<BR/>Y = Length|
|__UseWForScale__ (Boolean)|Defines whether the "W"-attribute of the Points used has an influence on the size of the rendered Billboards|
|__UseExtend__ (Boolean)|If enabled, the points stretch attribute will be applied to the drawn billboards.|
|__Offset__ (Vector3)|Moves the Billboards local point space.|
|__Orientation__ (Int32)|Defines how a billboard is aligned towards the camera:<BR/><BR/>If using point rotation, the orientation to the camera will be ignored.|
|__RotateZ__ (Single)|Rotates a billboard around its own axis without affecting the Orientation.|
|__RotationAxis__ (Vector3)|Defines how strongly the rotation influences the individual axis.|
|__Randomize__ (Single)|Multiplier for controlling the following random values|
|__RandomPhase__ (Single)|Phase value for changing the randomness. Can be animated with [Time], for example.<BR/>Note that this random seed is continuous and can be used for animations.|
|__RandomPosition__ (Vector3)|Amound of random offset along X, Y and Z axis.|
|__RandomRotate__ (Single)|Multiplier for random rotation|
|__RandomScale__ (Single)|Multiplier for random uniform scaling|
|__Color__ (Vector4)|Defines the color of the Billboards.<BR/>If a Texture is used this color will be multiplied.|
|__ColorVariationMode__ (Int32)|Defines how colors from the gradient will be sampled: <BR/><BR/>- RandomWithPhase will pick a random color. This will smoothly animate when changing RandomPhase.<BR/>- Scatter will pick a random color. Each points gets a random position that will NOT change.<BR/>- Spread will use the point's ordering in the buffer. 0 for the first point and 1 for the last. This spreading can be adjusted with the Spread options below.<BR/>- W uses the "w" attribute of the points. This can be useful when combined with a [ParticleSystem] that returns particle age in the W attribute.<BR/>- FogDistance can be combined with a [SetFog] operator to colorize points depending on their distance to the camera.|
|__ColorVariations__ (Gradient)|-|
|__ScaleDistribution__ (Int32)|Defines how the scale curve below will be sampled in the range between 0 .. 1. <BR/><BR/>- RandomWithPhase will pick a random scale position. This will smoothly animate when changing RandomPhase.<BR/>- Scatter will pick a random scale from the curve. Each points gets a random scale that will NOT change.<BR/>- Spread will use the point's ordering in the buffer. 0 for the first point and 1 for the last. This spreading can be adjusted with the Spread options below.<BR/>- W uses the "w" attribute of the points.<BR/>- FogDistance can be combined with a [SetFog] operator to scale points depending on their distance to the camera.|
|__Scales__ (Curve)|Scaling of the curve. Use the icon in the top right corner to edit this curve in a popup window.<BR/>|
|__SpreadLength__ (Single)|If using the Spread mode in on of the parameters above, this will change the with of the slice that settings (e.g. Colors) is applied. |
|__SpreadPhase__ (Single)|Can offset the spreadding range. This can be useful for "sliding" through a gradient of colors or sizes.|
|__SpreadPingPong__ (Boolean)|If enabled, the grandients and curves are mirrored when spread mode is active.|
|__SpreadRepeat__ (Boolean)|If enabled will repeat the speading slice. This can be especially useful when combined with smaller Spread length and Spread Offset.|
|__Texture___ (Texture2D)|-|
|__AtlasMode__ (Int32)|-|
|__AtlasSize__ (Int2)|Defines the number of cells in the connect texture atlas. This can be useful for distribution different random sprites with a single draw call.|
|__FxTexture__ (Texture2D)|The FX texture is an additional method of styling the sprites. It's applied in screenspace. <BR/>As an example: You coud connect a [Blob] image to fade out the sprites at the edges of the screen.|
|__FxTextureMode__ (Int32)|Switches how the FX-Texture is used.|
|__FxTextureAmount__ (Vector4)|-|
|__BlendMode__ (Int32)|Selects the Blendmode|
|__EnableDepthWrite__ (Boolean)|Defines whether Billboards cover themselves or are covered by or cover other 3D elements.|
|__AlphaCut__ (Single)|Bias value that can be used to influence how partially transparent pixels behave. It can be used to fine-tune the boundary to full transparency if an alpha mask is used|
|__TooCloseFadeOut__ (Boolean)|Points too close to the camera will fade out|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
