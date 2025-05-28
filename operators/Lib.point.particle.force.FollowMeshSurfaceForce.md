#  __FollowMeshSurfaceForce__
in [Lib.point.particle.force](lib)

___

Contains particles close the a surface of a simple(!) mesh geometry.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Amount__ (Single)|The accelleration towards and on the surface.|
|__RandomizeSpeed__ (Single)|A random factor on the target speed.|
|__SurfaceDistance__ (Single)|The distance above the surface the particles will try to maintain.<BR/><BR/>Note: The effect does not work well with negative distances.|
|__RandomSurfaceDistance__ (Single)|A random offset on the target surface distance.|
|__Spin__ (Single)|Add a random rotation. This could be useful for wiggling or veine like motions.|
|__RandomSpin__ (Single)|A continues random offset onto the spin. This can lead to more natural looking effects.|
|__RandomPhase__ (Single)|Can be used to animate the random offsets mentioned above.|
|__MeshBuffers__ (MeshBuffersRequired)|-|
|__ShowGizmo__ (GizmoVisibility)|When enabled shows an outline of the mesh if the output window has the Show Gizmos enabled.|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
