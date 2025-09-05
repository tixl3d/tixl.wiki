#  __MergeIntLists__
in [Lib.numbers.floats.process](lib)

___

Builds a integer  list buffer of defined size and allows to merge int lists into that.

This can be useful for defining [ArtNetOutput] packages.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputLists__ (List`1Required)|A list of int lists that should be merged.|
|__MaxSize__ (Int32)|Enforces the lenght of the resulting list if 0 or larger.|
|__StartIndices__ (List`1)|An optional list of start indices. <BR/><BR/>If set, it will start to write the connected lists to the defined indices.<BR/>E.g. if the indices are set to [0 and 20] the second list will be written starting from index.<BR/>If the first list is longer than 20 it will be |
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Collections.Generic.List`1[System.Int32]|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
