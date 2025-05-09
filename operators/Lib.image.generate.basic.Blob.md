#  __Blob__
in [Lib.image.generate.basic](lib)

___

Generates ellipses, circles, blobs, vignettes, and similar shapes.

Updated version of [_BlobOld] with slightly different functionality: uses an ellipse as a base rather than a rounded rectangle.
For other behaviours, consider [RoundedRect] or [RadialGradient].

Tips:
- Set "Feather" to a negative value to create a vignette.
- The background color is still visible on feathered edges when it's set to transparent.
- For more information on mipmaps, see the attached link about realtime rendering in TiXL.


Similar Ops: [NGon] [RoundedRect] [Rings] [RadialGradient] [LinearGradient] [Blob]

___

## Input Parameters
| Name (Relevancy & Type)    | Description                                                                                                                                              |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Image__ (Texture2D)      | Image to use as a background for the blob.<BR/>Drawn behind the background color.                                                                        |
| __Color__ (Vector4)        | Fill color of the blob.                                                                                                                                  |
| __Background__ (Vector4)   | Background color of the blob.                                                                                                                            |
| __Position__ (Vector2)     | X/Y position, in relative units.                                                                                                                         |
| __Stretch__ (Vector2)      | Stretches the blob unevenly.                                                                                                                             |
| __Scale__ (Single)         | Scales the blob evenly.                                                                                                                                  |
| __Feather__ (Single)       | Feather edges to reduce pixel artifacts.<BR/>Can also be used to blur the blob.<BR/>Set to a negative value to create a vignette.                        |
| __FeatherBias__ (Single)   | Weights the feathering towards one edge or the other of the blurred region.                                                                              |
| __Resolution__ (Int2)      | Output resolution in pixels. Set to 0 for dynamic resolution.                                                                                            |
| __Rotate__ (Single)        | Rotation amount in degrees.<BR/>Rotation is applied after Stretch and Scale, but before Position.                                                        |
| __GenerateMips__ (Boolean) | Generate mipmaps (scaled-down versions of this image for use in situations where many small copies are shown on screen.)<BR/>Will increase memory usage. |
| __BlendMode__ (Int32)      | Blend mode between the generated blob graphic and the backgrund image, if one is provided.                                                               |
| __TextureFormat__ (Format) | -                                                                                                                                                        |
## Outputs
| Name              | Type                        |
| ----------------- | --------------------------- |
| __TextureOutput__ | T3.Core.DataTypes.Texture2D |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
