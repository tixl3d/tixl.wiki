#  __TextSprites__
in [Lib.render.sprite](lib)

___

Creates Points and Sprites from text that can be animated and then rendered with [DrawPointSprites] or [DrawPointSpritesShaded].

This operator is an advanced solution that loads a BmFont font definition and the matching MSDF (multichannel distance field) texture and generates a set of buffers.
These buffers can then be modified and combined with other operators.

The Point buffer includes position, orientation, and W (size).
The Sprite buffer contains additional attributes for rendering like texture UV coordinates for characters, pivot, size, and layout information.

Some tips:
- You might replace the Point buffer with another buffer (e.g., [RadialPoints]).
- For rendering basic text usage, consider using [Text].

Check the examples.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Text__ (String)|-|
|__Filepath__ (String)|-|
|__Color__ (Vector4)|-|
|__Size__ (Single)|-|
|__Spacing__ (Single)|-|
|__LineHeight__ (Single)|-|
|__Position__ (Vector3)|-|
|__VerticalAlign__ (Int32)|-|
|__HorizontalAlign__ (Int32)|-|
|__OffsetBaseLine__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__PointBuffer__|T3.Core.DataTypes.BufferWithViews|
|__SpriteBuffer__|T3.Core.DataTypes.BufferWithViews|
|__Texture__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
