#  __SetRequestedResolution__
in [Lib.render.shading](lib)

___

Set the requested resolution (similar to the Resolution drop down of the output windows).

Please be sure to understand how TiXL handles resolutions before using this operator. Check the tutorial linked below.

Also see: [RequestedResolution]

___

## Input Parameters
| Name (Relevancy & Type)      | Description                                                                                               |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| __Texture__ (Texture2D)      | -                                                                                                         |
| __Resolution__ (Int2)        | Enforces a new resolution of both of these are greater than 1.                                            |
| __ScaleResolution__ (Single) | An optional scaling factor that is apply to either the original original or the new requested resolution. |
## Outputs
| Name       | Type                        |
| ---------- | --------------------------- |
| __Result__ | T3.Core.DataTypes.Texture2D |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
