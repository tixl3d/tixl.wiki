#  __TextSprites__
in [lib.3d.helper](lib)

___

Creates Points and Sprites from a text that can be animated and then rendered with [DrawPointSprites] or [DrawPointSpritesShaded].

This operator is an advanced solution that loads a BmFont fond definition and the matching MSDF (multichannel distance field) texture and generates a set of buffers.
This buffers can then be modified and combined with other operators.

The Point - buffer includes position, orientation and W (size).
The Sprite - buffer contains additional attributes for rendering like texture UV coordinates for characters, pivot, size and layout information.

Some tips:
- You might replace the Point buffer with another buffer (e.g. [RadialPoints].
- For rending basic text usage consider using [Text].

Check the examples.

___

## Outputs
|Name|Type|
|----|---|
|__PointBuffer__|T3.Core.DataTypes.BufferWithViews|
|__SpriteBuffer__|T3.Core.DataTypes.BufferWithViews|
|__Texture__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Text__|System.String||
|__Filepath__|System.String||
|__Color__|System.Numerics.Vector4||
|__Size__|System.Single||
|__Spacing__|System.Single||
|__LineHeight__|System.Single||
|__Position__|System.Numerics.Vector3||
|__VerticalAlign__|System.Int32||
|__HorizontalAlign__|System.Int32||
|__OffsetBaseLine__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
