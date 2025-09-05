#  __MapPointAttributes__
in [Lib.point.modify](lib)

___

Sets the points attribute and color from input attributes. This can be very powerful to remap point attributes.

Different modes allow you to...
- distribute the curve range along all points
- or use different mapping ranges.

You can also connect a texture to provide an override for the curve.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Points__ (BufferWithViewsRequired)|-|
|__InputMode__ (Int32)|Defines how the normalized input value is computed for each point.<BR/><BR/>- The default will use 0 for the first point and 1 for the last, interpolating between.<BR/>- F1 and F2 will use the point attributes. This can be very powerful, e.g., remap the age of particles to a color or size.<BR/>- Random will assign a random value between 0 and 1 for each point.<BR/>|
|__Strength__ (Single)|Defines how the effect is applied, with 0 effectively bypassing the effect.<BR/><BR/>Note the values below 0 or above 1 are allowed but might yield unpredictable effects.|
|__StrengthFactor__ (Int32)|-|
|__Mapping__ (Int32)|Allows the initial input value to be remapped. <BR/>Combining this with Range and Phase can be powerful to build transitions for animated effects.|
|__Range__ (Single)|Can rescale the input range. Smaller value will effectively narrow the range or increase the number of repetitions respectively.|
|__Phase__ (Single)|Allows the range to be shifted. This can be useful to build transitions or cycle through repetitive configurations.|
|__WriteTo__ (Int32)|Defines to which attribute the result should be written.|
|__WriteMode__ (Int32)|Allow different configurations of how the new values should be applied.|
|__MappingCurve__ (Curve)|Defines the actual remapping curve. <BR/>Note that only the x-range between 0 and 1 is used.|
|__ValueTexture__ (Texture2D)|Allows overriding the curve with a texture.|
|__WriteColor__ (Int32)|Defines how the gradient colors are applied.|
|__Gradient__ (Gradient)|Defines the colors to be applied for remapped input range.<BR/><BR/>Tip: Try to use a HOLD interpolated gradient with Random input mode.|
## Outputs
|Name|Type|
|----|---|
|__Output__|T3.Core.DataTypes.BufferWithViews|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
