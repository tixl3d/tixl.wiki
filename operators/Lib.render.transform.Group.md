#  __Group__
in [Lib.render.transform](lib)

___

Groups a sequence of incoming draw commands.

Although similar to [Execute] it also allows to [Transform] and override the color multiply for all operators further down (I.e. left) in the graph.


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Commands__ (CommandRequired)|-|
|__Translation__ (Vector3)|Moves the incoming subgraph<BR/><BR/>X (-left / +right), <BR/>Y (-down / + up), <BR/>Z (-forward/+backwards)<BR/>|
|__Rotation__ (Vector3)|Rotates the incoming subgraph around the following axes:<BR/><BR/>X: Horizontal axis<BR/>Y: Vertical axis<BR/>Z: Forward axis<BR/>|
|__Scale__ (Vector3)|Scales the incoming subgraph in the following directions:<BR/><BR/>X: Width<BR/>Y: Height<BR/>Z: Depth<BR/>|
|__UniformScale__ (Single)|Uniformly scales the incoming subgraph<BR/>|
|__IsEnabled__ (Boolean)|Enables / Disables the group|
|__Color__ (Vector4)|Everything in this group will be rendered with this color multiplied.|
|__ForceColorUpdate__ (Boolean)|Forces constant updating if the colors animation is ignored.|
|__EnableProfiling__ (Boolean)|Enabling this option will measure the time it took to update the content of this group.<BR/>This can be very useful for profiling and optimizing your designs.<BR/><BR/>You can see the measurements in the "IO Window". |
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
