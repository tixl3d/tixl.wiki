#  __LenseFlareSetupAdvanced__
in [Lib.render.shading](lib)

___

Same as [LenseFlareSetup] but all elements can be tweaked seperately.

Note: Some effects can have unpredicatable behaviour if the point light position matches the camera look target.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Brightness__ (Single)|Controls the intensity of all elements listed in the advanced options.|
|__RandomSeed__ (Int32)|Automatically creates different combinations of LenseFlares.<BR/><BR/>Elements include: MultiIris|
|__LightIndex__ (Int32)|Select the Index / ID of the Pointlight to which the Lenseflare is attached.|
|__RandomizeColor__ (Vector4)|Select a color to tint various elements.|
|__Digital__ (Single)|Intensity of secondary digital bars.|
|__Star__ (Single)|Brightness and magnitude of the primary stellar element in the center of the light.|
|__Center__ (Single)|Intensity and magnitude of the primary element in the center of the light.|
|__ColorEdgeGlow__ (Single)|Intensity and size of the secondary blobs at the edge of the flare.|
|__MultiIris__ (Single)|Intensity and transparency of the secondary lens reflections.|
|__Sparkle__ (Single)|Visibility and intensity of the secondary rainbow glitter at the edge of the image.|
|__Shimmer__ (Single)|Brightness and intensity of the primary glowing god rays.|
|__FlareSprites__ (Single)|Brightness and intensity of the primary horizontal streak.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
