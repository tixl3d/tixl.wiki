#  __Blend__
in [lib.img.fx](lib)

___

 BlendMode
0 - Normal
1 - Screen
2 - Multiply
3 - Overlay
4 - Difference
5 - Only ImageA.RGB

AlphaBlendModes
0 - normal
1 - Use ImageA.a
2 - Multiplay both
3 - Alpha 1


___

## Outputs
|Name|Type|
|----|---|
|__Output__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__ImageA__|SharpDX.Direct3D11.Texture2D|Required|
|__ColorA__|System.Numerics.Vector4||
|__ImageB__|SharpDX.Direct3D11.Texture2D|Required|
|__ColorB__|System.Numerics.Vector4||
|__BlendMode__|System.Int32||
|__AlphaMode__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
