#  __SetFog__
in [Lib.render.shading](lib)

___

Adds Fog to the incoming scene.

ProTip: If large meshes (for example a "quadmesh" as a ground plane) are not properly obscured by the fog, one possible reason could be that the tessellation is not high enough.

Useful combinations [ColorGradeDepth]. An Operator that allows objects far away from the camera to be colored differently than close objects.

Also see [SetEnvironment] and [DepthBufferAsGrayScale]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (Command)|-|
|__Distance__ (Single)|Defines how far away from the view the fog starts to appear.|
|__Bias__ (Single)|Defines the thickness and gradations of the fog.<BR/><BR/>A lower bias creates thin fog. <BR/>Meaning that the distance between the beginning of the fog until it becomes dense is very long. <BR/><BR/>A high bias creates dense fog.<BR/>The area in which it completely obscures the view is only a short distance behind the area in which it begins.<BR/>|
|__Color__ (Vector4)|Defines the color of the fog. <BR/>Tip you can use the alpha channel to fade out fog color impact.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
