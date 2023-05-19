#  __DelayTrigger__
in [lib.math.bool](lib)

___

Delays the change of boolean flag. This can be useful for implementation interaction where a value needs to stay true for minimum duration.

In "DelayTrue" mode, it will immediately switch to true, but delay switching back to false.

Note: This is NOT a queue. Frequent changes of the incoming signal can lead to the delayed state filter out changes within the delay duration.

In vvvv this op is called a MonoFlop.

___

## Outputs
|Name|Type|
|----|---|
|__DelayedTrigger__|System.Boolean|
|__RemainingTime__|System.Single|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Trigger__|System.Boolean|Required|
|__DelayDuration__|System.Single||
|__Mode__|System.Int32||
|__TimeMode__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
