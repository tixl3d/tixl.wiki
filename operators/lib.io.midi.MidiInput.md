#  __MidiInput__
in [Lib.io.midi](lib)

___

Provides input from connected MIDI devices. By default, the MIDI range from 0 to 127 is mapped to an output range from 0 to 1, which can be adjusted with the parameters. 
For smoothing the otput, damping is enabled by default. Reduce the damping parameter to improve latency. 

If you want to react to a range for controls (i.e., to the range of keys on a keyboard), you can use the ControlRange parameter. 
If this is something other than [0, 0], we map its range to the OutputRange (e.g., you could map two octaves of your keyboard to output values from 0 to 1). 

To support controllers that have controllers and note buttons with overlapping control IDs (like the APC Mini), we distinguish between different event types.

Useful combinations: [FloatToInt] [BooltoFloat] [BoolToInt] [FlipFlop] [HasBooleanChanged] [TriggerAnim]

Also see: [MouseInput] [KeyboardInput]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__OutputRange__ (Vector2)|-|
|__DefaultOutputValue__ (Single)|-|
|__Damping__ (Single)|-|
|__TeachTrigger__ (Boolean)|-|
|__EventType__ (Int32)|-|
|__Device__ (String)|-|
|__Channel__ (Int32)|-|
|__Control__ (Int32)|-|
|__ControlRange__ (Int2)|-|
|__PrintLogMessages__ (Boolean)|-|
|__ResetToDefaultTrigger__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|
|__Range__|System.Collections.Generic.List`1[System.Single]|
|__WasHit__|System.Boolean|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
