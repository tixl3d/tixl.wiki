#  __SequenceAnim__
in [Lib.numbers.anim.animators](lib)

___

Creates a visual sequencer that can be controlled by adding a string of numbers

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Sequence__ (String)|-|
|__SequenceIndex__ (Int32)|If there are several number sequences separated by a line break, this value can be used to select the row|
|__UpdateMode__ (Int32)|Defines how the sequence is executed|
|__Rate__ (Single)|Defines the speed at which the sequence is executed|
|__OutputMode__ (Int32)|Defines the format in which the values are output|
|__MinValue__ (Single)|Scales the lowest value to this limit|
|__MaxValue__ (Single)|Scales the highest value to this limit|
|__Bias__ (Single)|Bias for the min/max scaling|
|__RecordingMode__ (Int32)|Recording value might be useful for tapping in rhythms during a live set.<BR/>If there is an input (e.g. MidiInput) connected to recordValue, it will detect hits and write them to the cycle.<BR/><BR/>The different modes define how recording should work: Either continuous overdubbing or by clearing the complete cycle on recording start.<BR/>|
|__RecordValue__ (Single)|Input for recording a sequence of values|
|__OverrideTime__ (Single)|Overwrites the standard time of the T3 timeline|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|
|__WasStep__|System.Boolean|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
