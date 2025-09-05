#  __MidiClip__
in [Lib.io.midi](lib)

___

Creates a time clip bar within the DopeView of the Timeline, similar to how video editing apps show clips.
TimeClips can be moved by drag and drop and arranged next to and on top of each other (classic NLE non-linear editing).

When the time marker is running over / playing the time clip it is activated.

To load an image sequence into the DopeView of the Timeline [ImageSequenceClip] can be used.
[TimeClip] can be used to activate full node trees.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Filename__ (String)|Defines the storage location of the midi|
|__PrintLogMessages__ (Boolean)|Enables / disables output of the midi information into the Console window|
## Outputs
|Name|Type|
|----|---|
|__Values__|T3.Core.DataTypes.Dict`1[System.Single]|
|__ChannelNames__|System.Collections.Generic.List`1[System.String]|
|__DeltaTicksPerQuarterNote__|System.Single|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
