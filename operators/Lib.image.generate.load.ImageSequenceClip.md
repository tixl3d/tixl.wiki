#  __ImageSequenceClip__
in [Lib.image.generate.load](lib)

___

Loads an image sequence from a folder and adds it as a time clip bar within the DopeView of the Timeline, similar to how Video editing apps show clips.
These Clips can be moved by drag and drop and arranged next to and on top of each other (classic NLE non-liniear editing).

When the time marker is running over / playing the time clip it is activated and rendered.

To load an Operator tree into the DopeView of the Timeline [TimeClip] can be used.
[MidiClip] can be used to load linear Midi information into the scene.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__FilePath__ (String)|Defines the storage location of the image sequence.<BR/>|
|__FrameRate__ (Single)|Defines how many images per second are shown|
|__TriggerUpdate__ (Boolean)|Forces update if clicked or activated via a bool|
|__Color__ (Vector4)|Color value that tints / colors the image sequence|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
