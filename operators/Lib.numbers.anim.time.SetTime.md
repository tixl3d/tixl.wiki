#  __SetTime__
in [Lib.numbers.anim.time](lib)

___

Overrides the animation time of a sub-command graph.

Useful combination [PlayVideo] -> [Layer2d] -> [SetCommandTime]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SubTree__ (CommandRequired)|Scene input|
|__NewTime__ (SingleRelevant)|Offsets the start time<BR/>e.g. of a [PlayVideo] op when 'Offset mode' is set to 'Relative'|
|__OffsetMode__ (Int32)|Defines how the time is offset|
## Outputs
|Name|Type|
|----|---|
|__Result__|T3.Core.DataTypes.Command|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
