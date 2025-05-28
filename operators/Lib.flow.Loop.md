#  __Loop__
in [Lib.flow](lib)

___

Executes the sub graph multiple times. This can be very useful for iterating a drawing functions.

You can use [GetFloatVar] and [GetIntVar] to access the iterator variables. 

Please note that this operation creates draw calls for each interaction and thus is not meant for loop counts exceeding 1000 or more.

Please check the example.




___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|-|
|__Count__ (Int32)|-|
|__IndexVariable__ (String)|-|
|__ProgressVariable__ (String)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
