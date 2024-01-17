#  __StructuredBufferWithViews__
in [lib.dx11.buffer](lib)

___

Generates a GPU buffer with optional shader resource view and unordered access view. This 'BufferWithView' type makes it easier to use the buffer without generating new shader resource views.

You can access the views with [GetBufferComponents].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Count__ (Int32)|-|
|__Stride__ (Int32)|-|
|__CreateSrv__ (Boolean)|-|
|__CreateUav__ (Boolean)|-|
|__BufferFlags__ (UnorderedAccessViewBufferFlags)|-|
## Outputs
|Name|Type|
|----|---|
|__BufferWithViews__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
