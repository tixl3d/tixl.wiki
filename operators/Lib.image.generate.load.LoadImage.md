#  __LoadImage__
in [Lib.image.generate.load](lib)

___

Loads an image file as a Texture2D.

Some notes:
- Resources are cached, so accessing the same filename again will be much faster.
- An ImageBuffer will forward its size so that image FX operators will produce buffers of identical sizes.
- Mipmaps are created automatically.

Most image types are supported, but only in 8-bit.

To directly use an image from a URL use [LoadImageFromUrl]

___

## Outputs
|Name|Type|
|----|---|
|__Texture__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
