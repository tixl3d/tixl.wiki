#  __TriggerAnim__
in [Lib.numbers.anim.animators](lib)

___

Generate interactive animation values than can be triggered with a boolean value.
It offers a variety of shapes and modes.

Tips:
- Hold CTRL to directly manipulate rate and shape in the graph.
- Have a look at [HowToAnimate] to get some ideas on how to use this.

An example setup might be:

[HasValueIIncreased]->[TriggerAnim]->[SampleGradient]->[Blob]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Trigger__ (BooleanRelevant)|-|
|__Shape__ (Int32)|-|
|__AnimMode__ (Int32)|-|
|__Duration__ (Single)|-|
|__Base__ (Single)|-|
|__Amplitude__ (Single)|-|
|__Delay__ (Single)|-|
|__Bias__ (Single)|-|
|__TimeMode__ (Int32)|-|
|__UseTriggerVar__ (String)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|
|__HasCompleted__|System.Boolean|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
