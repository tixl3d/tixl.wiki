#  __ShadowPlane__
in [Lib.render.basic](lib)

___

Creates a Plane that is transparent except for a realtime rendered Shadowmap.

See [ShadowPlaneExample] on how to use it.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (Command)|Everything connected here will cast a shadow onto the ShadowPlane|
|__PlaneSize__ (Single)|Can be used to scale the ShadowPlane if shadows are cut off too early|
|__FOV__ (Single)|This defines the angle at which the light casts a shadow. <BR/>Since this operator treats any PointLight as a directional light this can be helpful if lightsources are very close to the ShadowPlane and have to cast shadows in a wide 'Field of View'.|
|__Resolution__ (Int32)|Sets the resolution of the 'ShadowMap'|
|__Color__ (Vector4)|Defines the Color and Opacity of the shadow.|
|__BlurRadius__ (Single)|Defines how strongly the shadows are blurred|
|__BlurDistribution__ (Vector2)|Defines how strongly the shadows in the center (X) and at the edge (Y) of the ShadowPlane are blurred.|
|__Center__ (Vector3)|Defines the Position of the ShadowPlane.<BR/>The default is slightly above the ground.<BR/>|
|__Rotation__ (Vector3)|-|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
