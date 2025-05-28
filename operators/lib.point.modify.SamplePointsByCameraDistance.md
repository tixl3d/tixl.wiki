#  __SamplePointsByCameraDistance__
in [Lib.point.modify](lib)

___

Changes the W value / F value of existing points based on their distance to the active camera.
For example, to make distant points appear larger or smaller than nearby points, etc.
Needs a Point source such as: [GridPoints], [RadialPoints], [SpherePoints] etc.
And [DrawPoints], [DrawLines] or similar in order to view the result.

Useful Combinations: [GridPoints] [TransformPoints]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViews)|Point input|
|__NearRange__ (Single)|Defines the minimum distance from which points are taken into account.|
|__FarRange__ (Single)|Defines the maximum distance from which points are taken into account.|
|__WForDistance__ (Curve)|Curve that defines which value the points are assigned based on their distance|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
