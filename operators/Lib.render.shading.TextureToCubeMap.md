#  __TextureToCubeMap__
in [Lib.render.shading](lib)

___

Converts a 2d texture ([loaded with [LoadImage]) into a cube map that can then be used by [SetEnvironment] for PBR image based lighting.
Currently TiXL spports Equirectangular Cubemaps.

If changing values and settings in this Operator does not cause any changes in the VIewport, it may be necessary to (temporarily) activate 'UpdateLive' in the following [SetEnvironment] op.

___

## Input Parameters
| Name (Relevancy & Type)       | Description                                                                                                                                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Image__ (Texture2DRequired) | -                                                                                                                                                                                                     |
| __Orientation__ (Single)      | Rotates the texture along the horizon.<BR/><BR/>If changing this value does not cause any changes in the VIewport, it may be necessary to activate 'UpdateLive' in the following [SetEnvironment] op. |
| __Resolution__ (Int32)        | Defines the resolution in pixels                                                                                                                                                                      |
## Outputs
| Name              | Type                        |
| ----------------- | --------------------------- |
| __OutputTexture__ | T3.Core.DataTypes.Texture2D |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
