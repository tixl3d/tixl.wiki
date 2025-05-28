#  __AnimValue__
in [Lib.numbers.anim.animators](lib)

___

Generates a repetitive LFO-like signal synced to the current BPM rate. It supports various shapes, modes and forms.

You can manipulate the rate and shape directly in the graph by dragging with CTRL+ left mouse button.

Some tips:
- Please checkout the [HowToAnimate] playground to see some applications.
- You can use [SetSpeedFactors] to override the incoming rate, which is very useful for live VJ setups.

- Also have a look at [AnimVec2], [AnimVec3], [TriggerAnim], [OscillateVec2] and [OscillateVec3]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__OverrideTime__ (Single)|Overwrites the internal standard time, e.g. with a [time] operator|
|__Shape__ (Int32)|Selects the form of the animation|
|__Rate__ (Single)|Defines the speed|
|__Ratio__ (Single)|Defines the ratio|
|__Phase__ (Single)|Linear offset for the timing|
|__Amplitude__ (Single)|defines the strongest value of the animation curve|
|__Offset__ (Single)|Linear offset for the value|
|__Bias__ (Single)|Changes the Bias for the selected shape|
|__AllowSpeedFactor__ (Int32)|Switches between SpeedFactors|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|
|__WasHit__|System.Boolean|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
