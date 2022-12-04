#  __StructuredBuffer2__
in [lib.dx11.buffer](lib)

___

Generates a GPU buffer with optional shader resource view and unordered access view.
This "BufferWithView" types makes it easier to use this buffer without generating new shader resource views.

You can access the views with [GetBufferComponents].

___

## Outputs
|Name|Type|
|----|---|
|__BufferWithViews__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Stride__|System.Int32||
|__Count__|System.Int32||
|__CreateSrv__|System.Boolean||
|__CreateUav__|System.Boolean||
|__BufferFlags__|SharpDX.Direct3D11.UnorderedAccessViewBufferFlags||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
