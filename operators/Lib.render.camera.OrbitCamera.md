#  __OrbitCamera__
in [Lib.render.camera](lib)

___

Provides common camera movement utilities for an easy dynamic camera setup.

This operator was previously known as RandomCamera.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|Scene input|
|__CameraTargetPosition__ (Vector3)|Position of the camera target|
|__FOV__ (Single)|Defines the field of view (fov) or focal length of the camera in degrees|
|__DistanceToTarget__ (Single)|Distance of the camera to the target|
|__SpinRate__ (Single)|Speed at which the camera rotates|
|__SpinOffset__ (Single)|Value in degrees that is added to the "SpinRate"|
|__OrbitAngleAndWobble__ (Vector2)|X = The height at which the camera rotates around the target<BR/>Y = Defines how much may be deviated from the first value at random|
|__AimRollAngleAndWobble__ (Vector2)|X = Rolls the camera to the right or left<BR/>Y = Defines how much may be deviated from the first value at random|
|__AimPitchAngleAndWobble__ (Vector2)|X = Camera Pitch<BR/>Y = Defines how much may be deviated from the first value at random|
|__AimYawAngleAndWobble__ (Vector2)|X = Turns the camera view to the left or right<BR/>Y = Defines how much may be deviated from the first value at random|
|__SpinAngleAndWobble__ (Vector2)|X = Same as "SpinOffset"<BR/>Y = Defines how much may be deviated from the first value at random|
|__WobbleSpeed__ (Single)|Defines how quickly the Y values vary in the "Wobble Settings".|
|__WobbleComplexity__ (Int32)|Defines the complexity with which the random values fluctuate|
|__Damping__ (Single)|Smoothes the random wobbling|
|__Seed__ (Int32)|Random seed to manipulate random values|
|__NearFarClip__ (Vector2)|Defines the start and end of the area in which objects are rendered by the camera.|
|__RotationOffset__ (Vector3)|Camera Rotation offset|
|__PositionOffset__ (Vector3)|-|
|__AspectRatio__ (Single)|Defines the aspect ratio|
|__Up__ (Vector3)|Defines the Up-Vector of the camera|
|__OverrideTime__ (Single)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|
|__Reference__|System.Object|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
