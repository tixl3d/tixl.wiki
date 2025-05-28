#  __MidiControlOutput__
in [Lib.io.midi](lib)

___

Send 7 bit ControlChange or Channel Pressure events to the selected device. The value is given either as an integer value between 0 and 127 or as a normalized float value between 0.0 and 1.0.

Values can either be sent continously (one value per frame) or only when the trigger input is sent a (temporary) boolean "true" value.
Sending continuously can lead to flooding of the receving device, so if possible, use the trigger option.

You can for instance use an [AnimValue]s "WasHit" output as the trigger and set it to a frequency that is sufficiently smooth for your purpose to reduce the load.

This node can be used in combination with [MidiNoteOutput] [MidiPitchbendOutput] and [MidiTriggerOutput] to create generative music or control hardware. See the [MidiNoteOutputExample]

AKA: aftertouch, pressure, cc, controller

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SendMode__ (Int32)|-|
|__TriggerSend__ (Boolean)|-|
|__CCorPressure__ (Int32)|-|
|__Device__ (String)|-|
|__ChannelNumber__ (Int32)|-|
|__ControllerNumber__ (Int32)|-|
|__Value__ (Int32)|-|
|__UseValueFloat__ (Boolean)|-|
|__ValueFloat__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
