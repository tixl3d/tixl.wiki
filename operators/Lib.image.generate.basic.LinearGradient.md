#  __LinearGradient__
in [Lib.image.generate.basic](lib)

___

Renders a linear color ramp defined by a gradient. This can be very useful in combination with [Steps].


Similar Ops: [NGon] [RoundedRect] [Rings] [RadialGradient] [LinearGradient] [Blob]

___

## Input Parameters
| Name (Relevancy & Type)    | Description                                                                                                                                                                                                                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Image__ (Texture2D)      | An optional background image. If connected allows to apply different BlendingModes.                                                                                                                                                                                                                     |
| __Gradient__ (Gradient)    | The gradient applied over width left and right from the Center position.<BR/>Tip: You can use the context menu to change gradient interpolation to Spline, Hold or Smooth.<BR/>Tip: You can also connect this an an input and to generate procedural gradients and switch between gradietn definitions. |
| __Width__ (Single)         | The width of the gradient with 1 being the extend defined by the SizeMode parameter.                                                                                                                                                                                                                    |
| __SizeMode__ (Int32)       | Defines what defines a unit of gradient width: The current image width or height.                                                                                                                                                                                                                       |
| __PingPong__ (Boolean)     | If enabled the gradient is mirrored resulting in a seamless image.                                                                                                                                                                                                                                      |
| __Repeat__ (Boolean)       | Repeats the gradient. This can be effective with the Offset parameter.                                                                                                                                                                                                                                  |
| __Rotation__ (Single)      | Rotates the gradient counter-clockwise.                                                                                                                                                                                                                                                                 |
| __Center__ (Vector2)       | Defines the center of the gradient. Sadly the y-axis points downwards.                                                                                                                                                                                                                                  |
| __Offset__ (Single)        | Offset the gradient with the amount defined by the OffsetMode parameter.                                                                                                                                                                                                                                |
| __OffsetMode__ (Int32)     | Defines wether the offset delta is a factor of the screen width or the gradient width.                                                                                                                                                                                                                  |
| __GainAndBias__ (Vector2)  | Applies bias and gain mapping. See the Wiki "Realtime Rendering for Artists"  for more details.                                                                                                                                                                                                         |
| __BlendMode__ (Int32)      | Defines how the gradient is blended onto the connected background image.                                                                                                                                                                                                                                |
| __Resolution__ (Int2)      | Overrides the resolution. Make sure to read to documentation on how TiXL handles resolutions.                                                                                                                                                                                                           |
| __GenerateMips__ (Boolean) | Enables generating mip maps. See the Wiki "Realtime Rendering for Artists"  for more details.                                                                                                                                                                                                           |
## Outputs
| Name              | Type                        |
| ----------------- | --------------------------- |
| __TextureOutput__ | T3.Core.DataTypes.Texture2D |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
