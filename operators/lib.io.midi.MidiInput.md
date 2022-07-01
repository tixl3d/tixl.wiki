#  __MidiInput__
in [lib.io.midi](lib)

___

Provides input from connected Midi devices. As a default, the Midi range from 0 ... 127 is mapped to an output range from 0 .. 1 which can be adjusted with the parameters.
For smoothing the output damping is enabled by default. Reduce the damping parameter to improve latency.

If you want to react to a range for controls (I.e. to the range of keys on a keyboard), you can use the ControlRange parameter. If this is something else than [0, 0] we map its range to the OutputRange.
(e.g. you could map two octaves of your keyboard to output values from 0 ... 1).

___

## Outputs
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__OutputRange__|System.Numerics.Vector2|Optional|
|__DefaultOutputValue__|System.Single|Optional|
|__Damping__|System.Single|Optional|
|__TeachTrigger__|System.Boolean|Optional|
|__Device__|System.String|Optional|
|__Channel__|System.Int32|Optional|
|__Control__|System.Int32|Optional|
|__ControlRange__|SharpDX.Size2|Optional|
|__PrintLogMessages__|System.Boolean|Optional|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
