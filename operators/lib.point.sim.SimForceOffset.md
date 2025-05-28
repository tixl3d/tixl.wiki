#  __SimForceOffset__
in [Lib.point.sim](lib)

___

Creates a gizmo with a spherical force that can be used to affect points

Needs a [DrawPoints], [DrawLines] or [DrawMeshAtPoints] or similar in order to become visible.

Needs Points as a base for example: [RadialPoints], [SpherePoints], [PointsOnMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__GPoints__ (BufferWithViews)|Point input|
|__Center__ (Vector3)|Defines the position of the Force|
|__Radius__ (Single)|Defines the size of the Force|
|__RadiusFallOff__ (Single)|Defines the the size of the falloff / smooth are|
|__RadialForce__ (Single)|Multiplier to increase the amount of force|
|__UseWForMass__ (Single)|Controls how much the F-Value is affected|
|__Variation__ (Single)|Randomizes the amount of the force|
|__Gravity__ (Vector3)|Adds a linear force on the defined axis|
|__ForceDecayRate__ (Single)|Defines how much the force decays based on the distance|
|__IsEnabled__ (Boolean)|Toggles the Force off / on|
## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
