#  __FilterPoints__
in [Lib.point.modify](lib)

___

Selects (i.e., picks) points based on the given criteria.

Can be used to reduce the overall amount of points to increase performance.

Useful combination [DrawPoints] [MeshFacesPoints] [MeshVerticesToPoints]

Vaguely similar [ClearSomePoints].

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__Count__ (Int32)|Defines how many points are allowed through the filter|
|__StartIndex__ (Int32Relevant)|Defines which point is defined as the first / starting point|
|__Step__ (Single)|Defines the distance between the selected points.<BR/>Or defines how many points are skipped during the selection if more than two points are passed through the filter.|
|__ScatterSelect__ (Single)|Scatters the selection by adding randomness to the indexes|
|__Seed__ (Int32)|Changes the random seed for the scatter effect|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
