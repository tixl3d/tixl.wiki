#  __Loop__
in [lib.exec](lib)

___

Executes the sub graph multiple times. This can be very useful for iterating a drawing functions.

You can use [GetFloatVar] and [GetIntVar] to access the iterator variables. 

Please note that this operation creates draw calls for each iteraction and thus is not meant for loop counts exceeding 1000 or more.

Please check the example.




___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Command__|T3.Core.DataTypes.Command|Required|
|__Count__|System.Int32||
|__IndexVariable__|System.String||
|__ProgressVariable__|System.String||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
