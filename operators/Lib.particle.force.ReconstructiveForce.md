#  __ReconstructiveForce__
in [Lib.particle.force](lib)

___

Blends the simulation particle points toward the original matching emit points.

Note: The effect is likely to produce unpredictable results if the number of emit points does not match the number of simulation points.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__TargetPoints__ (BufferWithViewsRequired)|-|
|__Strength__ (Single)|-|
|__DistanceMode__ (Int32)|-|
|__VolumeCenter__ (Vector3)|-|
|__VolumeStretch__ (Vector3)|-|
|__VolumeScale__ (Single)|-|
|__VolumeRotate__ (Vector3)|-|
|__FallOff__ (Single)|-|
|__Bias__ (Single)|-|
|__GizmoVisibility__ (GizmoVisibility)|-|
## Outputs
|Name|Type|
|----|---|
|__ParticleSystem__|T3.Core.DataTypes.ParticleSystem|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
