#  __TextureMapForce__
in [Lib.point.particle.force](lib)

___

Accelerate particles from a signed normal map. The map is stretched to the camera clip space.

This force can be very powerful in creating effects, such as particles flowing along images or tracing contours. It utilizes the R and G channels of the signed normal map to accelerate along the X and Y axes.

Important: This implies that the normal map needs to have negative values. One option is using [NormalMap] with the Gray_ToNormalizedRGBSigned mode. This can be especially potent when combined with the Rotation parameter.

Tip: You can also use the [ImageLevels] operator to verify that the texture contains negative values.

You can use the ViewConfinement and DepthConcentration parameters to keep the particles within the visible area for the camera view.

Please also check the example.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SignedNormalMap__ (Texture2DRequired)|-|
|__Amount__ (Single)|How much are the particles accelerated by the signed normal map.<BR/>You can use negative values to invert the direction.|
|__AmountXY__ (Vector2)|-|
|__AmountVariation__ (Single)|Add random variation to the amount of the effect. <BR/>You can use the BiasAndGain parameter to control the variation distribution.|
|__Twist__ (Single)|-|
|__TwistVariation__ (Single)|-|
|__Spin__ (Single)|Applies a rotation along the view direction.|
|__SpinVariation__ (Single)|Add a random offset to the twist rotation. Use BiasAndGain to control the amount of random distribution|
|__VariationGainAndBias__ (Vector2)|Controls the random distribution. Please check [BiasAndGainExample] and read the documentation on Wiki -> Rendering for Artists.|
|__ViewConfinement__ (Single)|Applies a force to push particles back into view.|
|__DepthConcentration__ (Single)|Applies force to push particles towards distanced from the camera that is defined by CenterDepth.|
|__CenterDepth__ (Single)|Target distance from the camera plane when applying DepthConcentration.|
|__ShowGizmo__ (GizmoVisibility)|-|
## Outputs
|Name|Type|
|----|---|
|__Particles__|T3.Core.DataTypes.ParticleSystem|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
