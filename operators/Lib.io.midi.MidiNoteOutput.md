#  __MidiNoteOutput__
in [Lib.io.midi](lib)

___

Send Midi notes to the selected device on the given channel. The velocity is provided either as an integer between 0 and 127 or as a normalized float value between 0.0 and 1.0

When NoteWhileTriggered is selected, a note is played while the TriggerSend input is boolean "true". When it turns "false" a NoteOff command is sent to the receiving device.
When NoteFixedDuration is selected, a note starts when the TriggerSend input is boolean "true" and ends after the time in DurationInSecs has passed or if another new note is triggered (to prevent overlapping or hanging notes).

This node can be used in combination with [MidiControlOutput], [MidiPitchbendOutput] and [MidiTriggerOutput] to create generative music or control hardware.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__TriggerSend__ (Boolean)|-|
|__SendMode__ (Int32)|-|
|__Device__ (String)|-|
|__ChannelNumber__ (Int32)|-|
|__NoteNumber__ (Int32)|-|
|__Velocity__ (Int32)|-|
|__UseVelocityFloat__ (Boolean)|-|
|__VelocityFloat__ (Single)|-|
|__DurationInSecs__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
