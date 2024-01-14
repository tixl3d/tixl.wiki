#  __TriggerAnim__
in [lib.anim](lib)

___

Generate interactive animation values than can be triggered with a boolean value.
It offers a variety of shapes and modes.

Tips:
- Hold CTRL to directly manipulate rate and shape in the graph.
- Have a look at [HowToAnimate] to get some ideas on how to use this.

An example setup might be:

[HasValueIIncreased]→[TriggerAnim]→[SampeGradient]→[Blob]

___

## Outputs
| Name             | Type           |
| ---------------- | -------------- |
| __Result__       | System.Single  |
| __HasCompleted__ | System.Boolean |
## Parameters
| Name           | Type           | Relevancy |
| -------------- | -------------- | --------- |
| __Trigger__    | System.Boolean | Relevant  |
| __Shape__      | System.Int32   |           |
| __AnimMode__   | System.Int32   |           |
| __Duration__   | System.Single  |           |
| __StartValue__ | System.Single  |           |
| __EndValue__   | System.Single  |           |
| __Delay__      | System.Single  |           |
| __Bias__       | System.Single  |           |
| __TimeMode__   | System.Int32   |           |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
