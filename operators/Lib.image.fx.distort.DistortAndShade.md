#  __DistortAndShade__
in [Lib.image.fx.distort](lib)

___

Uses two images to distort (create a bevel / emboss effect) that can look like textured glass

Also see [Displace]

For similar effects see: [Steps] [DetectEdges] [FakeLight]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ImageA__ (Texture2DRequired)|-|
|__ImageB__ (Texture2DRequired)|-|
|__Displacement__ (Single)|Controls the direction and intensity of the effect|
|__Center__ (Vector2)|Shifts the direction from which image A is distorted by image B|
|__Shading__ (Single)|Controls the visibility / brightness of image B|
|__ShadeColor__ (Vector4)|Defines a color which is multiplied with Image B<BR/><BR/>(Only visible when the 'shading' value is increased)|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
