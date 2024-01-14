#  __DrawLinesBuildup__
in [lib.point.draw](lib)

___

Renders incomming points are growing strokes. The points' W attribute has the encode the U progress of the the extend of the strokes. 

This operator requires a texture with a [LinearGradient] that is transparent that the ends.

Another approach would be [SvgToPoints]→[PrepareSvgLineTransition]→[ListToBuffer]→[DrawLinesBuildup].


___

## Outputs
| Name       | Type                      |
| ---------- | ------------------------- |
| __Output__ | T3.Core.DataTypes.Command |
## Parameters
| Name                   | Type                              | Relevancy |
| ---------------------- | --------------------------------- | --------- |
| __GPoints__            | T3.Core.DataTypes.BufferWithViews | Required  |
| __Color__              | System.Numerics.Vector4           |           |
| __LineWidth__          | System.Single                     |           |
| __ShrinkWithDistance__ | System.Single                     |           |
| __TransitionProgress__ | System.Single                     |           |
| __VisibleRange__       | System.Single                     |           |
| __Texture___           | SharpDX.Direct3D11.Texture2D      |           |
| __EnableTest__         | System.Boolean                    |           |
| __EnableDepthWrite__   | System.Boolean                    |           |
| __BlendMod__           | System.Int32                      |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
