#  __CalcDispatchCount__
in [lib.dx11.compute](lib)

___

Uses the ThreadCount information from a compute shader to convert an element count into a thread group dispatch count.

For 2D Textures, also see [SizeToDispatchCount].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ThreadGroupSize__ (Int3Required)|-|
|__Count__ (Int32Required)|-|
## Outputs
|Name|Type|
|----|---|
|__DispatchCount__|T3.Core.DataTypes.Vector.Int3|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
