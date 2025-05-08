#  __Locator__
in [Lib.render.gizmo](lib)

___

Can be used to add a visible transform gizmo and its position in a scene (only visible if 'Toggle Gizmos and Floor Grid' are enabled in the Output window).

The 'Pos' output can be linked to the 'Translation' input of any operator synchronize (link) their position.
(e.g. a [PointLight] with any mesh or geometry via [Transform] and the [GodRays] effect).

The 'Distance to Camera' output allows using the locator as a visible target for [DepthOfField].

Helpful in combination with [TransformPoints], [TransformMesh]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Position__ (Vector3)|Defines the position of the Locator|
|__Size__ (Single)|Scales the Locator (only visible if 'Toggle Gizmos and Floor Grid' are enabled in the Output window)|
|__Thickness__ (Single)|Defines the thickness of the visible Locator|
|__Color__ (Vector4)|Defines the color of the Locator|
|__Label__ (String)|Text field to give the locator a name that can be seen in the viewport|
|__EnableDepthTest__ (Boolean)|Toggles whether the locator writes to the Z-buffer. Can be helpful if the locator is not visible.|
|__Visibility__ (GizmoVisibility)|Defines the settings that control the visibility of the locator<BR/><BR/>Off = Locator always invisible<BR/>On = Locator always visible<BR/>IfSelected = Locator becomes visible when selected in the 'Graph' Window<BR/>Inherit = Locator is visible when 'Toggle Gizmos and Floor Grid' is activated<BR/>|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
|__Pos__|System.Numerics.Vector3|
|__DistanceToCamera__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
