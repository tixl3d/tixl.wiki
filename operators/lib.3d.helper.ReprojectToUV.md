#  __ReprojectToUV__
in [lib.3d.helper](lib)

___

Uses a camera projection and the UV layout of the incoming mesh to reproject an image onto a geometry.

This can useful for uses like projection mapping or imersive media installations.

Note:

For the setup to work correctly make sure that...
- the FOV of the viewer camera is wide enough.
- the aspect ratio of the viewer camera matches the texture resolution

See [ReprojectToUvExample].

___

## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Color__|System.Numerics.Vector4||
|__Texture__|SharpDX.Direct3D11.Texture2D|Relevant|
|__Mesh__|T3.Core.DataTypes.MeshBuffers|Required|
|__CameraReference__|System.Object|Required|
|__Resolution__|SharpDX.Size2||
|__ClearColor__|System.Numerics.Vector4||
|__TextureFormat__|SharpDX.DXGI.Format||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
