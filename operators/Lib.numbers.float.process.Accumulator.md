#  __Accumulator__
in [Lib.numbers.float.process](lib)

___

Accumulates a value with the incoming rate.

Note that the increment is a rate that get multiplied with the current frame duration: With an increment of 1 you have a full value change of 1 unit after one second.

Similar to [Time].
For a variant that does not count up linearly / smooth but in steps, see [Counter]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Accumulate__ (Int32)|-|
|__Running__ (Boolean)|-|
|__Increment__ (Single)|Defines how quickly / intensively the accumulator counts up|
|__StartValue__ (Single)|Defines the number with which the accumulator starts counting.<BR/><BR/>Notice: On the fly changes are only applied after the reset trigger has been used|
|__ResetTrigger__ (Boolean)|Resets the accumulator|
|__Modulo__ (Single)|Additional modulo that can be useful to make the values loop.<BR/>This parameter is ignored when 0.|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
