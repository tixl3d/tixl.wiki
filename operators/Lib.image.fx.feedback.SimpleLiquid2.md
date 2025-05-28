#  __SimpleLiquid2__
in [Lib.image.fx.feedback](lib)

___

This Simple Detailed Fluid effect is a port of 'https://www.shadertoy.com/view/sl3Szs' by Lomateron.

Parameters:

It yields very interesting results when combined with an FX Texture that can include the following channels:
- RB -> Velocity vectors (0.5 is neutral)
- G -> Mass
- A -> Effect Amount

Each of these channels can be multiplied with the ApplyFxTexture parameter.

The SpeedFactor is applied on each frame and can be used for adding friction (values smaller than 1) or dynamism (values larger than 1) to the system.
The StabilizeFactor will lower too intense and amplify too low mass values.
The iteration count will speed up the processing of the application.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__TriggerReset__ (Boolean)|-|
|__Gravity__ (Vector2)|-|
|__BorderStrength__ (Single)|-|
|__MassAttraction__ (Single)|-|
|__ApplyFxTexture__ (Single)|-|
|__FX_RG_Velocity__ (Single)|-|
|__SpeedFactor__ (Single)|-|
|__FX_B_AddRemoveMass__ (Single)|-|
|__StabilizeFactor__ (Single)|-|
|__ResetFillFactor__ (Single)|-|
|__MouseClick_Force__ (Single)|-|
|__OnClick_AddRemoveMass__ (Single)|-|
|__FxTexture__ (Texture2D)|-|
|__Iterations__ (Int32)|-|
## Outputs
|Name|Type|
|----|---|
|__ColorBuffer__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
