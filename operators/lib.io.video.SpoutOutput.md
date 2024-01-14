#  __SpoutOutput__
in [lib.io.video](lib)

___

Spout live video output.

We recommend to use the R8G8B8A8_UNorm texture format for output. You adjust the render form by using a [RenderTarget] like in this example:

[TorusMesh]→[DrawMesh]→[RenderTarget]→[SpoutOutput].


___

## Outputs
| Name              | Type                         |
| ----------------- | ---------------------------- |
| __TextureOutput__ | SharpDX.Direct3D11.Texture2D |
## Parameters
| Name           | Type                         | Relevancy |
| -------------- | ---------------------------- | --------- |
| __Texture__    | SharpDX.Direct3D11.Texture2D | Required  |
| __SenderName__ | System.String                |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
