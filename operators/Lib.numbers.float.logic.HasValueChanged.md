#  __HasValueChanged__
in [Lib.numbers.float.logic](lib)

___

Tests whether the incoming value has changed by a defined threshold and outputs this as a Boolean

Similar to [HasValueIncreased]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Value__ (Single)|Value to be tested|
|__Threshold__ (Single)|If the value has changed more than is defined here the output boolean will be set accordingly|
|__Mode__ (Int32)|Defines how the value is tested for the boolean to be 'True'|
|__MinTimeBetweenHits__ (Single)|Timing threshold|
|__PreventContinuedChanges__ (Boolean)|Can prevent unstable results in certain scenarios|
## Outputs
|Name|Type|
|----|---|
|__HasChanged__|System.Boolean|
|__Delta__|System.Single|
|__DeltaOnHit__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
