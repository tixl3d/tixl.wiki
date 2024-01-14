#  __SimpleLiquid2__
in [lib.img.fx](lib)

___

This Simple Detailed Fluid effect is a port the of https://www.shadertoy.com/view/sl3Szs by Lomateron.

Parameters:

It yields very interesting results when combined with an FX Texture that can include the following channels:
- RB → Velocity vectors (0.5 neutral)
- G → Mass
- A → Effect Amount 

Each of these channels can then multiplied with the ApplyFxTexture parameter.

.SpeedFactor is multiplied on each frame and can be used for adding friction (smaller than 1) or dynamic (largen than 1) to the system.
.StabilizeFactor will lower too intense and amplify too low mass values.

Iteration count will speed up the processing my app






___

## Outputs
| Name            | Type                         |
| --------------- | ---------------------------- |
| __ColorBuffer__ | SharpDX.Direct3D11.Texture2D |
## Parameters
| Name                      | Type                         | Relevancy |
| ------------------------- | ---------------------------- | --------- |
| __TriggerReset__          | System.Boolean               |           |
| __Gravity__               | System.Numerics.Vector2      |           |
| __BorderStrength__        | System.Single                |           |
| __MassAttraction__        | System.Single                |           |
| __ApplyFxTexture__        | System.Single                |           |
| __FX_RG_Velocity__        | System.Single                |           |
| __FX_B_AddRemoveMass__    | System.Single                |           |
| __SpeedFactor__           | System.Single                |           |
| __StabilizeFactor__       | System.Single                |           |
| __ResetFillFactor__       | System.Single                |           |
| __MouseClick_Force__      | System.Single                |           |
| __OnClick_AddRemoveMass__ | System.Single                |           |
| __FxTexture__             | SharpDX.Direct3D11.Texture2D |           |
| __Iterations__            | System.Int32                 |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
