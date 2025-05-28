#  __ScreenCloseUp__
in [Lib.image.fx.stylize](lib)

___

Uses the incoming 2D image and puts it on a virtual LCD / screen in a 3D scene that looks as if it is being filmed by a real camera (including depth of field etc)

Works great with [PlayVideo] or any [RenderTarget] or [ScreenCapture].

Additional ops can be used to emphasize the illusion of a real camera such as: [ChromaticAbberation], [ColorGrade], [Grain]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__Zoom__ (Single)|Defines the distance to the virtual LCD / Screen|
|__Target__ (Vector2)|Offsets the Target of the virtual camera|
|__Tilt__ (Vector2)|Tilts / offsets the virtual camera without moving the target <BR/>X = Left / Right<BR/>Y = Up / Down|
|__FogStrength__ (Single)|Defines the intensity of the fog (looks like a vignette)|
|__Glossy__ (Single)|Defines the glossiness of the screen|
|__DepthOfField__ (Single)|Defines how large the depth of field range is|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
