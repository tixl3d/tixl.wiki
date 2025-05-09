#  __RadialGradient__
in [Lib.image.generate.basic](lib)

___

Generates an image with a radial gradient.


Similar Ops: [NGon] [RoundedRect] [Rings] [RadialGradient] [LinearGradient] [Blob]

___

## Input Parameters
| Name (Relevancy & Type)        | Description                                                                                                                                                                                                                                                                                               |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Image__ (Texture2D)          | An optional background image. If connected allows to apply different BlendingModes.                                                                                                                                                                                                                       |
| __Gradient__ (Gradient)        | The gradient from the center towards to outer edge defined by Radius.<BR/><BR/>Tip: You can use the context menu to change gradient interpolation to Spline, Hold or Smooth.<BR/>Tip: You can also connect this an an input and to generate procedural gradients and switch between gradietn definitions. |
| __Width__ (Single)             | Radius or Width of the gradient (depending wether in Polar Coordinates mode)                                                                                                                                                                                                                              |
| __Offset__ (Single)            | Offsets the gradient. One 1 unit per width.                                                                                                                                                                                                                                                               |
| __BiasAndGain__ (Vector2)      | Applies bias and gain mapping. See the Wiki "Realtime Rendering for Artists"  for more details.                                                                                                                                                                                                           |
| __PingPong__ (Boolean)         | If enabled the gradient is mirrored resulting in a seamless image.                                                                                                                                                                                                                                        |
| __Repeat__ (Boolean)           | Repeats the gradient. This can be effective with the Offset parameter.                                                                                                                                                                                                                                    |
| __Center__ (Vector2)           | -                                                                                                                                                                                                                                                                                                         |
| __PolarOrientation__ (Boolean) | If enabled the gradient will be apply in a clockwise sweep around the center.                                                                                                                                                                                                                             |
| __BlendMode__ (Int32)          | Defines how the gradient is blended onto the connected background image.                                                                                                                                                                                                                                  |
| __Resolution__ (Int2)          | Overrides the resolution. Make sure to read to documentation on how TiXL handles resolutions.                                                                                                                                                                                                             |
## Outputs
| Name              | Type                        |
| ----------------- | --------------------------- |
| __TextureOutput__ | T3.Core.DataTypes.Texture2D |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
