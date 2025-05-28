#  __NdiOutput__
in [Lib.io.video](lib)

___

NDI live video output. R8G8B8A8_UNorm texture format  or R8G8B8A8_Typeless is required for output. You can adjust the render format by using a ConvertFormat op or [RenderTarget] like in this example: [TorusMesh]->[DrawMesh]->[RenderTarget]->[SpoutOutput].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Texture__ (Texture2D)|-|
|__SenderName__ (String)|-|
|__FrameRate__ (Int32)|-|
|__EnableAlpha__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
