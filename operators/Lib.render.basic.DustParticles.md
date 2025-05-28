#  __DustParticles__
in [Lib.render.basic](lib)

___

Creates a volume around the camera in which points that behave like dust or snow are spawned and repeated / wrapped infinitely.

Tip: This effect can be combined with [SetFog], [DepthOfField], [MotionBlur] among others.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Refresh__ (Boolean)|If no particles are visible double click to reset the particle simulation<BR/><BR/>This can become necessary if a change in parameters such as 'count' or 'WrapSize' result in no particles being displayed|
|__Count__ (Int32)|Controls the number of particles<BR/>Changing this setting may require a refresh|
|__WrapSize__ (Single)|Changes the size of the volume around the camera in which particles are spawned and repeated<BR/>Changing this setting may require a refresh|
|__OffsetVolume__ (Vector3)|Offsets the Volume that spawns and wraps the particles from the position of the camera|
|__Color__ (Vector4)|Defines the color of the particles|
|__Size__ (Single)|Defines the Size of the particles|
|__Gravity__ (Vector3)|Adds a linear force in the defined axis|
|__NoiseAmount__ (Single)|Changes the speed of the noise animation|
|__NoiseFrequency__ (Single)|Changes the granularity of the noise<BR/>Higher values create many small spatially limited turbulences<BR/>Lower values create movements that affect more particles at the same time|
|__NoiseVariation__ (Single)|Adds a per particle noise variation|
|__Phase__ (Single)|Changes the Phase / Random Seed of the Noise Animation|
|__TrailLength__ (Int32)|Adds a tail of particles to each particle|
|__TrailColor__ (Vector4)|Defines the color of the trails|
|__TrailWidth__ (Single)|changes the thickness of the trails|
|__FadeNearest__ (Single)|Defines how close to the camera the particles start to fade out|
|__EnableZWrite__ (Boolean)|Enables / disables Z-Writing / sorting|
|__BlendMode__ (Int32)|Defines what blendmode is used to render the particles|
|__Texture___ (Texture2D)|Input for a custom texture which overrides the default point / blob|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
