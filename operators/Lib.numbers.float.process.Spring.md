#  __Spring__
in [Lib.numbers.float.process](lib)

___

Adds a bounce effect to the incoming value.

Also known as jump, bounce, wobble, rubber, flex

A similar op: [Damp] [SpringVec2] [SpringVec3]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Value__ (SingleRequired)|Value Input|
|__Tension__ (Single)|Defines the rigidity of the spring.<BR/>Lower values produce slower and more intense bounce.|
|__Strength__ (Single)|Defines the strength of the spring.<BR/>Higher values produce faster and longer bouncing.|
|__UseAppRunTime__ (Boolean)|Checking this box will cause the spring calculations to use RunTime instead of FxTime for their timing.<BR/><BR/>This means the damping shape/speed will not be affected by any changes you might make to playback speed (such as pausing or reversing the timeline).|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
