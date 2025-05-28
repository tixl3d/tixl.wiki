#  __MidiPitchbendOutput__
in [Lib.io.midi](lib)

___

Send 14 bit pitchbend events to the selected Device on the given Channel. The value can be provided either as an integer value between -8192 and 8191 or as a normalized float value between -1.0 and 1.0.

Values can either be sent continously (one value per frame) or only when the trigger input is sent a (temporary) boolean "true" value.
Sending continuously can lead to flooding of the receving device, so if possible, use the trigger option.

You can for instance use an [AnimValue]s "WasHit" output and set it to a frequency that is sufficiently smooth for your purpose to reduce the load.

This node can be used in combination with [MidiNoteOutput] [MidiControlOutput] and [MidiTriggerOutput] to create generative music or control hardware. See the [MidiNoteOutputExample]

AKA: pitch, pitchbend, transpose, detune

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SendMode__ (Int32)|-|
|__TriggerSend__ (Boolean)|-|
|__Device__ (String)|-|
|__ChannelNumber__ (Int32)|-|
|__Pitch__ (Int32)|-|
|__UsePitchFloat__ (Boolean)|-|
|__PitchFloat__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
