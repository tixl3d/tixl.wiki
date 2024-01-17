#  __PlayVideo__
in [lib.img.video](lib)

___

Uses Windows Media Foundation to play a video file. To ensure seek precision while editing, it enforces seeking if timeline playback is paused. If timeline playback is running, it will only seek if the video playback drift exceeds the resync threshold. If this threshold is too small, playback will stutter. If it's excessively large, syncing might be off.

Important: Media Foundation returns textures in BGRA format. This might not work for some draw operators like [Layer2d]. Please insert a [ConvertFormat] operator to convert the format.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Path__ (String)|-|
|__Volume__ (Single)|-|
|__ResyncThreshold__ (Single)|-|
|__OverrideTimeInSecs__ (Single)|-|
|__Loop__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Texture__|SharpDX.Direct3D11.Texture2D|
|__Duration__|System.Single|
|__HasCompleted__|System.Boolean|
|__UpdateCount__|System.Int32|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
