#  __MouseInput__
in [Lib.io.input](lib)

___

Allows the real-time manipulation of any values using the mouse / trackpad

If the mouse pointer is moved over the output window, the values of the X and Y axes of the mouse movements are evaluated and can control any functions. The left mouse button can also be evaluated as a boolean.

Useful combinations: [Vec2ToVec3] [Vector2Components] [BoolToFloat] [Transform] [TransformMesh]

Also see: [KeyboardInput] [MidiInput]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__DoUpdate__ (Boolean)|Allows forcing permanent updating|
|__OutputMode__ (Int32)|Defines the method in which the pointer position is to be evaluated.|
|__Scale__ (Single)|Multiplies / amplifies the output values|
## Outputs
|Name|Type|
|----|---|
|__Position__|System.Numerics.Vector2|
|__IsLeftButtonDown__|System.Boolean|
|__Position3d__|System.Numerics.Vector3|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
