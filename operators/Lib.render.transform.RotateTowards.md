#  __RotateTowards__
in [Lib.render.transform](lib)

___

Rotates the incoming scene / objects towards a specified target.

Also known as 'LookAt'

Useful combination: Using the position output of a [Locator] creates a visible Target in the viewport with an interactive transform gizmo (if 'toggle gizmos and floor grid' are turned on in the Output window)

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Command__ (CommandRequired)|Scene / Object input that will be rotated to look towards the set target|
|__AlternativeTarget__ (Vector3)|Input for a 'Pos' value<BR/>For example from a [Locator] node.|
|__RotationOffset__ (Vector3)|Values to offset the rotation of the incoming scene / object|
|__LookTowards__ (Int32)|Defines whether the incoming scene turns towards the active camera or towards the defined 'AlternativeTarget'|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.Command|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
