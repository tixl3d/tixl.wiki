#  __DelayTrigger__
in [Lib.numbers.bool.process](lib)

___

Delays the change of a boolean flag. This can be useful for implementing interactions where a value needs to stay true for a minimum duration. In "DelayTrue" mode, it will immediately switch to true but delay switching back to false. Note: This is NOT a queue. Frequent changes of the incoming signal can lead to the delayed state filtering out changes within the delay duration. In vvvv, this op is called a MonoFlop.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Trigger__ (BooleanRequired)|-|
|__DelayDuration__ (Single)|-|
|__Mode__ (Int32)|-|
|__TimeMode__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__DelayedTrigger__|System.Boolean|
|__RemainingTime__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
