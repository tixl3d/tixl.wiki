#  __DrawLinesBuildup__
in [Lib.point.draw](lib)

___

Renders incoming points as growing strokes. The points' W attribute encodes the U progress of the extension of the strokes.

This operator requires a texture with a [LinearGradient] that is transparent at the ends.

Another approach would be [SvgToPoints]->[PrepareSvgLineTransition]->[ListToBuffer]->[DrawLinesBuildup].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViewsRequired)|-|
|__Color__ (Vector4)|-|
|__LineWidth__ (Single)|-|
|__ShrinkWithDistance__ (Single)|-|
|__TransitionProgress__ (Single)|-|
|__VisibleRange__ (Single)|-|
|__Texture___ (Texture2D)|-|
|__EnableTest__ (Boolean)|-|
|__EnableDepthWrite__ (Boolean)|-|
|__BlendMod__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
