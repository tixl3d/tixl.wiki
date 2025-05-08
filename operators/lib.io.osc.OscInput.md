#  __OscInput__
in [Lib.io.osc](lib)

___

Receives OSC input from a connected server. 

In most scenarios it is useful to record some input messages and then pick the relevant addresses by using a [SelectFloatFromDict] or [SelectVec2FromDict] operator.

You might want to adjust the default OSC port in the settings window to see a visual indication of incoming messages in the timeline bar.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Port__ (Int32)|OSC port to listen on. <BR/><BR/>Changing this parameter will discard recorded values and reconnect.|
|__Address__ (String)|An optional filter to the collected OSC addresses. The first match to this filter will be used for the float output parameter.<BR/><BR/>This can be useful to directly pick a channel without the need to insert an [SelectFloatFromDict] operator.<BR/><BR/>This list is automatically filled with all addresses used by incoming OSC message after connecting to that port. This list is shared between all OscInput operators listing to that port. <BR/>Next to the address there is an indicator for the data-type of that address. E.g. <ff> for a vec2 or <ddd> for a double precision Vec3.|
|__UseKeyValuePairs__ (Boolean)|Many applications (e.g. Super Collider) send their data bundled as a list of key value pairs. Enabling this option will use the keys as another segment of the address path.|
|__GroupKeysAsPaths__ (String)|-|
|__FilterKeys__ (String)|-|
|__SearchFilterKey__ (String)|This is an additional method of filtering OSC messages: <BR/><BR/>If KeyValue pairs are enabled only messages which have a key with the given pattern will be filtered.|
|__SearchPattern__ (String)|This is a regular expression pattern, so it can not only match single strings but a range of values.|
|__PrintLogMessages__ (Boolean)|Logs all received OSC messages to the console window which can be very useful for debugging.<BR/><BR/>Enabling it can have a performance impact, it can lead to excessive log output.  Tip: You can click on console log message to jump to the Operator that printed the message.|
|__IsListening__ (Boolean)|-|
## Outputs
|Name|Type|
|----|---|
|__Contents__|T3.Core.DataTypes.Dict`1[System.Single]|
|__Values__|System.Collections.Generic.List`1[System.Single]|
|__WasTrigger__|System.Boolean|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
