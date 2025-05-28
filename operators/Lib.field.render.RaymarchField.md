#  __RaymarchField__
in [Lib.field.render](lib)

___

Renders the connected shader graph SDF.

It uses the followed [SetMaterial], [SetFog] and [PointLight] override. 
It will correctly initialize the depth buffer so the output can be blended with other geometry like meshes.

Please checkout the examples.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SdfField__ (ShaderGraphNodeRequired)|-|
|__Color__ (Vector4)|A color multiplier. You could also use [SetSDFMaterial] or [SetMaterial] for this.|
|__AmbientOcclusion__ (Vector4)|Will apply an ambient occlusion color depending on the AO Distance parameter.<BR/>You can use the alpha chanel to control the intensity.<BR/>Also try light colors ot add some kind of inner glow effect.|
|__AoDistance__ (Single)|Controls the distance and intensity of the Ambient Occlusion.|
|__TextureScale__ (Single)|Scale texture defined by the [SetMaterial].|
|__UVMapping__ (Int32)|Provides various options to generate UVs for the field.|
|__NormalSamplingD__ (Single)|Defines the look-up distance when calculating the surface normal. This controls how sharp objects appear.<BR/>Too small values will cause artifacs. Larger values wll apply some sort of smoothing effect.|
|__MaxSteps__ (Single)|The number of raymarching steps. This has a major impact on the quality and performance. Normal values are between 50 and 150.<BR/>|
|__MinDistance__ (Single)|The distance threshold when the raymarchin is marked as completed.|
|__MaxDistance__ (Single)|A threshold after which the raymarching is aborted.|
|__StepSize__ (Single)|An intialia; scaling factor. Lowering this can be useful to reduce artifacts caused by invalid Lipschitz continuities (e.g. by applying noise).|
|__DistToColor__ (Single)|An minor factor that can help to reduce edge artifacts for compositing into the scene.|
## Outputs
|Name|Type|
|----|---|
|__DrawCommand__|T3.Core.DataTypes.Command|
|__ShaderCode__|System.String|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
