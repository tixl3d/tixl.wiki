#  __ChannelMixer__
in [Lib.image.color](lib)

___

Adjusts the color of an incoming image.

Each column defines a color channel of the output, whereas the incoming components are multiplied by a factor and summed up.
Finally, a value is added to each component.

You can do a lot of things with this operator, like:
- converting to grayscale
- extracting an alpha channel to grayscale
- inverting an image
- swapping color channels.

Check the presets for examples.
For more natural color correction, try [Adjust Color].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture2d__ (Texture2DRequired)|-|
|__MultiplyR__ (Vector4)|-|
|__MultiplyG__ (Vector4)|-|
|__MultiplyB__ (Vector4)|-|
|__MultiplyA__ (Vector4)|-|
|__Add__ (Vector4)|-|
|__GenerateMipmaps__ (Boolean)|-|
|__ClampResult__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
