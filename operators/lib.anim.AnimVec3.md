#  __AnimVec3__
in [lib.anim](lib)

___

Generates a repetitive LFO-like signal syned to the current BPM rate. It supports various shapes, modes and forms.

You can manipulate the rate and shape directly in the graph by dragging with CTRL+ left mouse button.

Some tips:
- Please checkout the [HowToAnimate] playground to see some applications.
- You can use [SetSpeedFactors] to override the incoming rate, which is very useful for live VJ setups.

- Also have a look at [AnimValue], [AnimVec2], and [TriggerAnim].


___

## Outputs
|Name|Type|
|----|---|
|__Result__|System.Numerics.Vector3|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__OverrideTime__|System.Single||
|__Shape__|System.Int32||
|__Rates__|System.Numerics.Vector3||
|__RateFactor__|System.Single||
|__Phases__|System.Numerics.Vector3||
|__Amplitudes__|System.Numerics.Vector3||
|__AmplitudeFactor__|System.Single||
|__Offsets__|System.Numerics.Vector3||
|__Bias__|System.Single||
|__Ratio__|System.Single||
|__AllowSpeedFactor__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
