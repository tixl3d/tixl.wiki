#  __Sketch__
in [lib.img.generate](lib)

___

Allows to add sketches as annoations or storyboards.

You create multiple pages and switch between them by selecting or animating the PageIndex.
Use the ShowAs parameter to toggle between showing the sketches as a single frame (e.g. as a comment), until the next frame (e.g. as a story board or animation), or with onion skinning.

You can also use the following keyboard short-cuts:

[P] -  Draw mode
[E] - Erase mode
[0-9] - Select brush size

___

## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|SharpDX.Direct3D11.Texture2D|
|__Points__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__StrokeSize__|System.Single||
|__StrokeColor__|System.Numerics.Vector4||
|__Background__|System.Numerics.Vector4||
|__Filename__|System.String||
|__Scene__|T3.Core.DataTypes.Command||
|__InputImage__|SharpDX.Direct3D11.Texture2D||
|__ShowOnionSkin__|System.Boolean||
|__OverridePageIndex__|System.Int32||
|__Resolution__|SharpDX.Size2||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
