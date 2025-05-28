#  __RepeatMeshAtPoints__
in [Lib.mesh.generate](lib)

___

Creates a new mesh that repeats the incoming mesh at each point.
Note: 
Warning: With detailed meshes, or very large scaled meshes and or a very high number of points, this Operator can take up a lot of resources.

Also see: [DrawMeshAtPoints]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__InputMesh__ (MeshBuffersRequired)|Input for Meshes like [LoadObj], [TorusMesh] etc.|
|__Points__ (BufferWithViewsRequired)|Input for Points such as [SpherePoints], [GridPoints] or [PointsOnMesh] etc.|
|__Scale__ (Single)|Defines the size of the meshes that are distributed at the points.|
|__UseWForSize__ (Boolean)|Defines whether the "W" value will influence the scaling of the incoming meshes.|
|__WStretchAmount__ (Vector3)|Non-Uniformly scales the Meshes.|
|__UseStretch__ (Boolean)|Controls whether the "Stretching" values from operators such as [RandomizePoints] or [TransformPoints] are used.|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
