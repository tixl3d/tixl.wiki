#  __ParticleSimulation__
in [lib.point.sim](lib)

___

Collects emit points into a buffer and increases their age over time. The age is stored in the W parameter of the points.

The returned points can be used particle simulations using Operators line...
 - [SimNoise], [SimDirectedForce]

... drawing with Operators like...
- [DrawBillboards], [DrawPoints], [DrawMeshAtPoints]

You can also use the [TrailPoint] operator to create ribbon-like effects.


Note: This was previously called [ColledSpawnPoints].

___

## Outputs
|Name|Type|
|----|---|
|__OutBuffer__|T3.Core.DataTypes.BufferWithViews|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__EmitPoints__|T3.Core.DataTypes.BufferWithViews|Required|
|__Emit__|System.Boolean||
|__MaxParticleCount__|System.Int32||
|__UseAging__|System.Boolean||
|__AgingRate__|System.Single||
|__MaxAge__|System.Single||
|__ClampAtMaxAge__|System.Boolean||
|__Reset__|System.Boolean||
|__Freeze__|System.Boolean||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
