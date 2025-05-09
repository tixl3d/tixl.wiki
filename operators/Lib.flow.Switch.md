#  __Switch__
in [Lib.flow](lib)

___

Switches between connected graphs. Can be used to "cut" between scenes.
The index starts with 0 for the first input and will wrap on values exceeding the count of connected inputs.

Tip: 
- use index -1 to activate non (I.e. disable all)
- use index -2 to activate all

The naming of this operator diverges from the Pick... convention like [PickColor], [PickImage] etc because it also allows to execute "nothing" or all connected inputs. 
This is a a consequence of command being the only "type" that doesn't return data but only executes connected commands.

For a more visual approach see [TimeClip].


___

## Input Parameters
| Name (Relevancy & Type)            | Description                                                                                                                                                                                                                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Commands__ (CommandRequired)     | Scene Input                                                                                                                                                                                                                                         |
| __Index__ (Int32)                  | Selects which connection is active starting from 0.<BR/>-1 deactivates all incoming scenes.<BR/>-2 activates all incoming scenes.<BR/><BR/>Note that the index is wrapped: If you have two inputs connected, an index of 2 will route to the first. |
| __OptimizeInvalidation__ (Boolean) | If enabled TiXL will only invalidate the active connection. This can significantly improve performance for very complex scenes with thousands of Ops.<BR/>This feature is experimental and might have unexpected side effects.                      |
## Outputs
| Name       | Type                      |
| ---------- | ------------------------- |
| __Output__ | T3.Core.DataTypes.Command |
| __Count__  | System.Int32              |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
