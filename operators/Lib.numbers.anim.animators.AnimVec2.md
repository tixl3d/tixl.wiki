#  __AnimVec2__
in [Lib.numbers.anim.animators](lib)

___

Generates a repetitive LFO-like signal synced to the current BPM rate. It supports various shapes, modes and forms.

You can manipulate the rate and shape directly in the graph by dragging with CTRL+ left mouse button.

Some tips:
- Please checkout the [HowToAnimate] playground to see some applications.
- You can use [SetSpeedFactors] to override the incoming rate, which is very useful for live VJ setups.

- Also have a look at [AnimValue], [AnimVec3], [TriggerAnim], [OscillateVec2] and [OscillateVec3]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__OverrideTime__ (Single)|-|
|__Shape__ (Int32)|-|
|__Rates__ (Vector2)|-|
|__RateFactor__ (Single)|-|
|__Phases__ (Vector2)|-|
|__Amplitudes__ (Vector2)|-|
|__AmplitudeFactor__ (Single)|-|
|__Offsets__ (Vector2)|-|
|__Bias__ (Single)|-|
|__Ratio__ (Single)|-|
|__AllowSpeedFactor__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Numerics.Vector2|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
