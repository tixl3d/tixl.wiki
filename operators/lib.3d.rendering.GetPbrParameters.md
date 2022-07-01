#  __GetPbrParameters__
in [lib.3d.rendering](lib)

___

Fetches the current render setting buffers from the context. This includes things like materials.

___

## Outputs
|Name|Type|
|----|---|
|__PbrParameterBuffer__|SharpDX.Direct3D11.Buffer|
|__AlbedoColorMap__|SharpDX.Direct3D11.ShaderResourceView|
|__EmissiveColorMap__|SharpDX.Direct3D11.ShaderResourceView|
|__RoughnessSpecularMetallicOcclusionMap__|SharpDX.Direct3D11.ShaderResourceView|
|__NormalMap__|SharpDX.Direct3D11.ShaderResourceView|
|__BrdfLookupMap__|SharpDX.Direct3D11.ShaderResourceView|
|__PrefilteredSpecularMap__|SharpDX.Direct3D11.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
