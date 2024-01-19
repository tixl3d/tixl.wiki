On this page we gather Operators and parameters that need clarification before proper documentation can be written.

### Operators that may need renaming
[Invert] functions like a NOT gate, so could be renamed `Not` to be consistent with the other bool math operators.
The existing [Not] operator functions like an XOR gate, and should be renamed `Xor`.

### Operators that need clarification


### Parameters that need clarification
Camera
- AspectRatio
- Near Clip (and Far Clip and how it affects Z-Fighting) (Example: Keep NearClip as high as possible and as high as neccessary and FarClip as low as possible and high as neccessary. This helps to prevent Z-fighting (flickering faces). Btw. these settings greatly affects the Focus of Depth of Field - is this something that can be fixed / made independent?

SSAO
- Boost shadows






