#  __Displace__
in [Lib.image.fx.distort](lib)

___

Uses two images to distort (create a bevel / emboss effect) that can look like textured glass

Also see [DistortAndShade]

TIP: For the intensityGradient mode, the displacement map should have a high quality texture format like R32.

For similar effects see: [Steps] [DetectEdges] [FakeLight]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2DRequired)|-|
|__DisplaceMap__ (Texture2DRequired)|-|
|__Displacement__ (Single)|Controls the intensity of the displacement|
|__DisplacementOffset__ (Single)|Shifts the direction from which image A is distorted by image B|
|__Twist__ (Single)|Twists the displacement|
|__Shade__ (Single)|Darkens the effect|
|__SampleCount__ (Int32)|A higher sample count increases the quality of the effect but decreases the performance|
|__DisplaceMapSampling__ (Single)|Controls the fidelity / detail of the displacement.<BR/>Lower values create a finer less deep displacement.<BR/>Higher values lose detail but create more depth.|
|__SampleSpread__ (Single)|Controls the sample spread|
|__SampleOffset__ (Single)|Controls how much and whether the displacement embosses or bevels the image|
|__DisplaceMapOffset__ (Vector2)|Shifts / transforms the position of the DisplaceMap|
|__WrapMode__ (TextureAddressMode)|Defines if and how the image is repeated at its edge|
|__DisplaceMode__ (Int32)|Selects the displacement mode / technique|
|__GenerateMips__ (Boolean)|Turns the generation of MipMaps on / off|
|__RGSS_4xAA__ (Boolean)|Enable 4× oversampling. This sometimes increases smoothness but has a significant performance overhead. |
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
