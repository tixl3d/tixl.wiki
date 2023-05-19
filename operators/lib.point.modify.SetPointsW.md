#  __SetPointsW__
in [lib.point.modify](lib)

___

Sets the W attribute of points from a curve.

Different modes allow to...
- distribute the curve range along all points
- or use different mapping ranges.

You can also connect a texture to provide override the curve.

___

## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Amount__|System.Single||
|__Mapping__|System.Int32||
|__Mode__|System.Int32||
|__Range__|System.Single||
|__Phase__|System.Single||
|__WCurve__|T3.Core.DataTypes.Curve||
|__Points__|T3.Core.DataTypes.BufferWithViews|Required|
|__ValueTexture__|SharpDX.Direct3D11.Texture2D||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
