#  __LinkToMidiTime__
in [lib.io.midi](lib)

___

This helper uses MIDI time clock events to drive the playback time. This can be useful for live performances when you want to sync visuals to a clock provided by a DAW like Ableton or Traktor. Tip: When connecting the SyncTrigger parameter to a [MidiInput] and [HasValueIncreased], be sure to disable damping on the MidiInput.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubGraph__ (Command)|-|
|__ResyncTrigger__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Commands__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
