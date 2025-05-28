#  __MidiTriggerOutput__
in [Lib.io.midi](lib)

___

Send ProgramChange or Sequencer commands to the selected Device on the chosen Channel. The ProgramChangeNumber is given as an integer between 0 and 127.

All parameters are sent when a trigger is received in the respective input.
It should only be a momentary, one frame long "true" value to not flood the receiving gear.

Be aware that not many applications actually react to these triggers! Hardware is more likely to have them implemented.

This node can be used in combination with [MidiNoteOutput] [MidiControlOutput] and [MidiPitchbendOutput] to create generative music or control hardware.

AKA: programchange, start, stop, continue, tempo, bpm

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Device__ (String)|-|
|__ChannelNumber__ (Int32)|-|
|__TriggerProgramChange__ (Boolean)|-|
|__ProgramChangeNumber__ (Int32)|-|
|__TriggerStart__ (Boolean)|-|
|__TriggerStop__ (Boolean)|-|
|__TriggerContinue__ (Boolean)|-|
|__TriggerTempoEvent__ (Boolean)|This trigger sends Toolls current BPM value to the receiving device.|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
