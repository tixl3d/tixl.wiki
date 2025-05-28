#  __GetFloatVar__
in [Lib.flow.context](lib)

___

Fetches a float variable from the context.

Use [SetFloatVar] to set the variable further up the graph. Also [GetIntVar]

Important:
If you're using this together with [Loop], don't forget to use 'f' as the normalized progress variable.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__VariableName__ (String)|Note: When used with [Loop] this is frequently "f".|
|__FallbackDefault__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
