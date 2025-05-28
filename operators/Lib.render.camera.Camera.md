#  __Camera__
in [Lib.render.camera](lib)

___

Sets the camera for the subgraph.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|-|
|__Position__ (Vector3)|X (-left / +right), Y (-down / + up), Z (-forward/+backwards) coordinates of the current view position. <BR/><BR/>The default z-position is 2.41 behind the centered scene origin so that a [Layer2d] with a size of 2 precisely fills the screen height for a Field of view (Fov) of 45°.|
|__Target__ (Vector3)|The view target of the camera. The line between the Position and the Target defines the view direction.|
|__FOV__ (Single)|Defines the field of view (FOV) or focal length of the camera in degrees|
|__Roll__ (Single)|Rotates the camera right / left|
|__PositionOffset__ (Vector3)|-|
|__AlsoOffsetTarget__ (Boolean)|-|
|__RotationOffset__ (Vector3)|-|
|__ViewportShift__ (Vector2)|-|
|__NearFarClip__ (Vector2)|Defines the start and end of the area in which objects are rendered by the camera.|
|__AspectRatio__ (Single)|Enforce as fixed aspect ratio for the camera view. <BR/>For values smaller or equal 0 this settings is ignored and the current view's aspect-ratio is automatically used. When setting this parameter to a positive window the content get's stretched with the aspect of the output window.|
|__Up__ (Vector3)|Defined a helping vector to control the rotation of the camera. If the the view direction approaches the Up-Vector, camera motion becomes instable because of gimbal lock.<BR/><BR/>This needs to be adjusted in cases where the camera needs to point directly up or down.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
|__Reference__|System.Object|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
