#  __SetPlaybackTime__
in [Lib.numbers.anim.time](lib)

___

An advanced playback control that will move the current playhead to the defined time. 


This can be useful in complex VJ setups. Only use this operator if you know what you're doing. 
Setting the PlaybackTime frequently can interfere with user interactions like editing keyframes. 

Note: For this operator to work, the playback must be running.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubGraph__ (CommandRequired)|-|
|__TimeInBars__ (Single)|-|
|__TriggerMode__ (Int32)|-|
|__Enabled__ (Boolean)|-|
|__ShowLogMessages__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Commands__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
