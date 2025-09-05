#  __RequestedResolution__
in [Lib.render.utils](lib)

___

Has the function of extracting the resolution from an operator that is initialized later (for example a [Rendertarget]) in order to use it at an earlier point in the node tree.

To do this, you can connect the 'Resolution' input of a render target to the output of the 'RequestResolution'. The requested resolution can now be extracted and used again.

Also see [SetRequestedResolution]

___

## Outputs
|Name|Type|
|----|---|
|__Size__|T3.Core.DataTypes.Vector.Int2|
|__Width__|System.Int32|
|__Height__|System.Int32|
|__AspectRatio__|System.Single|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
