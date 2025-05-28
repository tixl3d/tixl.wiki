#  __PlayVideo__
in [Lib.io.video](lib)

___

Uses Windows Media Foundation to play a video file. To ensure seek precision while editing, it enforces seeking if timeline playback is paused. If timeline playback is running, it will only seek if the video playback drift exceeds the resync threshold. If this threshold is too small, playback will stutter. If it's excessively large, syncing might be off.

[SetCommandTime] can be used to control / offset the video playback and speed: [PlayVideo] -> [Layer2D] -> [SetCommandTime]

Important: Media Foundation returns textures in BGRA format. This might not work for some draw operators like [Layer2d]. Please insert a [ConvertFormat] operator to convert the format.

Note: If this is flickering, you can try to deactivate Idle Motion from the timline control bar.



___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Path__ (String)|Path to the videofile|
|__Volume__ (Single)|Defines the volume of the sound output|
|__ResyncThreshold__ (Single)|Threshold for timing resyncing|
|__OverrideTimeInSecs__ (Single)|Defines whether the video is shifted forwards or backwards in time|
|__Loop__ (Boolean)|When activated, the video is repeated endlessly|
|__IsPreciseAtPlayback__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Texture__|T3.Core.DataTypes.Texture2D|
|__Duration__|System.Single|
|__HasCompleted__|System.Boolean|
|__UpdateCount__|System.Int32|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
