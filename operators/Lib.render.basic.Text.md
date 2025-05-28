#  __Text__
in [Lib.render.basic](lib)

___

Creates flat 2D Text as an Object in 3D Space from bitmap fonts.
For each Character a quad mesh is generated. [TextSprites] can be used to manipulate these generated Objects.

Any String Operator like [AString], [RandomString] etc. can be used as string input.

The Fonts used consist of a BmFont font definition file and the matching MSDF (multichannel distance field) texture

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputText__ (String)|String / Input for the text to be drawn|
|__Color__ (Vector4)|defines which color the surfaces of the letters have|
|__Shadow__ (Vector4)|Defines the color / opacity of the shadow that appears as an outline<BR/>Colors brighter than 1 create a glow effect|
|__Position__ (Vector2)|Offsets the position of the Text element|
|__FontPath__ (String)|Defines which font is used|
|__Size__ (Single)|Uniformly scales the Text|
|__Spacing__ (Single)|Defines how wide the gaps between the letters and words are|
|__LineHeight__ (Single)|Defines the space between the lines, if there are more than 1|
|__VerticalAlign__ (Int32)|Defines how high the letters are in relation to the pivot.<BR/><BR/>Top: The pivot point is on the row line<BR/>Middle: The letters are centered above the pivot<BR/>Bottom: The pivot is at the bottom of the letters such as 'y' 'g' etc.|
|__HorizontalAlign__ (Int32)|Defines where the pivot is located in the horizontal position|
|__CullMode__ (CullMode)|Defines whether / which surface is rendered invisible|
|__EnableZTest__ (Boolean)|Activates / deactivates whether the text covers / is covered by other elements.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
