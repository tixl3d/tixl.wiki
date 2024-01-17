#  __AnimValue__
in [lib.anim](lib)

___

Generates a repetitive LFO-like signal synced to the current BPM rate. It supports various shapes, modes and forms.

You can manipulate the rate and shape directly in the graph by dragging with CTRL+ left mouse button.

Some tips:
- Please checkout the [HowToAnimate] playground to see some applications.
- You can use [SetSpeedFactors] to override the incoming rate, which is very useful for live VJ setups.

- Also have a look at [AnimVec2], [AnimVec3], and [TriggerAnim].


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Shape__ (Int32)|-|
|__Rate__ (Single)|-|
|__Ratio__ (Single)|-|
|__Phase__ (Single)|-|
|__Amplitude__ (Single)|-|
|__Offset__ (Single)|-|
|__Bias__ (Single)|-|
|__OverrideTime__ (Single)|-|
|__AllowSpeedFactor__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|
|__WasHit__|System.Boolean|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
