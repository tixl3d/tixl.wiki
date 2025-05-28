#  __ExtrudeCurves__
in [Lib.mesh.generate](lib)

___

Generates a mesh by extruding a set of points along a set of other points.

The extrusion is done along the z-axis. This means that the rail points should be aligned in a way that z is pointing along the rail.

Also the normals are directly taken from the extruded points z-axis. You can use the [VisualizePoints] to verify the alignment and adjust it it [TransformPoints] in point space.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__RailPoints__ (BufferWithViewsRequired)|-|
|__ProfilePoints__ (BufferWithViewsRequired)|-|
|__UseWAsWidth__ (Boolean)|-|
|__Width__ (Single)|-|
|__UseExtend__ (Boolean)|-|
|__UVsDirection__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Output2__|T3.Core.DataTypes.MeshBuffers|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
