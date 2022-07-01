#  __ChannelMixer__
in [lib.img.adjust](lib)

___

Adjusts the color of an incoming image.

Each row defined a color-channel of the output where as the incoming components are multiplied by a factor summed up .
Finnally a value is added to each component.

You can do a lot of things with this operator, like
- converting to grayscale
- extracting an alpha channel to grayscale
- invert an image
- swap color channels.

Check the presets for examples.
For a more natural color correction try [Adjust Color]

___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Texture2d__|SharpDX.Direct3D11.Texture2D|Required|
|__MultiplyR__|System.Numerics.Vector4|Optional|
|__MultiplyG__|System.Numerics.Vector4|Optional|
|__MultiplyB__|System.Numerics.Vector4|Optional|
|__MultiplyA__|System.Numerics.Vector4|Optional|
|__Add__|System.Numerics.Vector4|Optional|
|__GenerateMipmaps__|System.Boolean|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
