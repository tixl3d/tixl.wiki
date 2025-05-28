#  __Sketch__
in [Lib.image.generate.misc](lib)

___

Allows adding sketches as annotations or storyboards. You can create multiple pages and switch between them by selecting or animating the PageIndex. Use the ShowAs parameter to toggle between showing the sketches as a single frame (e.g., as a comment), until the next frame (e.g., as a storyboard or animation), or with onion skinning. You can also use the following keyboard shortcuts:

[P] - Draw mode
[E] - Erase mode
[0-9] - Select brush size

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Scene__ (Command)|-|
|__InputImage__ (Texture2D)|-|
|__Filename__ (String)|-|
|__StrokeSize__ (Single)|-|
|__StrokeColor__ (Vector4)|-|
|__Background__ (Vector4)|-|
|__ShowOnionSkin__ (Boolean)|-|
|__OverridePageIndex__ (Int32)|-|
|__Resolution__ (Int2)|-|
## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|T3.Core.DataTypes.Texture2D|
|__Points__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
