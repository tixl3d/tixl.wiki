#  __OscOutput__
in [Lib.io.osc](lib)

___

Send out OSC signals to a receiver.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SendTrigger__ (Boolean)|Enables sending messages. If you want a continuous value stream, consider disabling the OnlySendChanges option.<BR/><BR/>Tip: Reduce the send rate, you can connect an [AnimValue].WasTrigger.|
|__IpAddress__ (String)|The target IP address which should be visible. If connection is not possible, check firewall settings and try to use ping.|
|__Port__ (Int32)|The target port on the receiver side.|
|__Address__ (String)|The target address should start with a forward slash.<BR/><BR/>Please refer to the OSC documentation.|
|__Reconnect__ (Boolean)|-|
|__Values__ (SingleRelevant)|One or more values to send. You can connect multiple float values to send.<BR/><BR/>This parameter is ignored (not sent) if default. Click on the parameter name to reset it.|
|__ValuesList__ (List`1Relevant)|-|
|__IntValues__ (Int32Relevant)|One or more values to send. You can connect multiple int values to send.<BR/><BR/>This parameter is ignored (not sent) if default. Click on the parameter name to reset it.|
|__IntValuesList__ (List`1Relevant)|-|
|__Strings__ (String)|One or more strings to send. You can connect multiple strings to send.<BR/>The strings will always be sent after the float values.<BR/><BR/>This parameter is ignored (not sent) if default. Click on the parameter name to reset it.|
|__OnlySendChanges__ (Boolean)|If enabled, packages will only be sent if any of the parameters or the address changes.|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Command|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
