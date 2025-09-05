#  __SetRequestedResolution__
in [Lib.render.shading](lib)

___

Set the requested resolution (similar to the Resolution drop-down of the output windows).

Please be sure to understand how Tooll handles resolutions before using this operator. Check the tutorial linked below.

Also see: [RequestedResolution]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2D)|-|
|__Resolution__ (Int2)|Enforces a new resolution if both of these are greater than 1.|
|__ScaleResolution__ (Single)|An optional scaling factor that is applied to either the original or the new requested resolution.|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
