#  __LoadImage__
in [lib.img.generate](lib)

___

Loads an image file as a Texture2d.

Some notes: 

- Resources are cached, so that when you access that filename again, it will load much faster.
- An ImageBuffer will forward their size so that image fx operators and will produce buffers of idential sizes.
- Mipmaps will be created automatically.

Most image types are supported, but only 8bit.

___

## Outputs
|Name|Type|
|----|---|
|__Texture__|SharpDX.Direct3D11.Texture2D|
|__ShaderResourceView__|SharpDX.Direct3D11.ShaderResourceView|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
