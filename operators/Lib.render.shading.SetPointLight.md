#  __SetPointLight__
in [Lib.render.shading](lib)

___

Adds a point light into the scene which illuminated geometry using a combination of "Color", "Intensity" and "Decay".

Beware that [SetEnvironment] also affects the lighting in your scene, even if you are not using it, because every scene is always lit by a Default CubeMap (that can be deactivated by manually adding a [SetEnvironment]).

Currently a maximum of 8 Pointlights can be used in your scene. For example by daisychaining them right before your graph goes into the camera.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (Command)|-|
|__Position__ (Vector3)|Changes the position of the PointLight:<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)|
|__Intensity__ (Single)|Increases or decreases the intensity of the light in relation to its decay.<BR/>|
|__Color__ (Vector4)|Sets the color of the light.|
|__Range__ (Single)|This setting is currently ignored. It is recommended to use the "Decay" Setting instead.<BR/>|
|__Decay__ (Single)|Controls how far the light shines into the scene.<BR/><BR/>A low decay setting means the light is shining far.<BR/>A high decay setting means the light reaches a short distance.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
