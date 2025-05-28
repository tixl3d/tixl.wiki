#  __SampleGradient__
in [Lib.numbers.color](lib)

___

Defines a gradient that can then be sampled into a color or used further by [GradientsToTexture] or other operators.
Left clicking the Gradient in the graph- or in the parameters-window adds a color sample.
Dragging a color sample to the lower border removes it.

The first output returns the sampled color.
The second output the gradient structure.

Right click in the parameter window gradient to adjust interpolation mode or save presets.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__SamplePos__ (SingleRelevant)|Defines which color is given out|
|__Gradient__ (Gradient)|Defines the color gradient<BR/><BR/>Left-click adds a new color sample<BR/>Dragging the color sample down deletes it|
|__Interpolation__ (Int32)|Defines how the color is interpolated between the different samples on the gradient|
## Outputs
|Name|Type|
|----|---|
|__Color__|System.Numerics.Vector4|
|__OutGradient__|T3.Core.DataTypes.Gradient|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
