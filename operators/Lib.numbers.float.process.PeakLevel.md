#  __PeakLevel__
in [Lib.numbers.float.process](lib)

___

Analyzes the incoming value changes and outputs information about the peaks

Output:
1. attack level (float): Attack level
2. foundPeak (bool): Did the incoming value just reach a peak True / False
3. timeSincePeak (float): How much time has passed since the last peak
4. movingSum (float): Passing on the incoming value

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Value__ (Single)|-|
|__Threshold__ (Single)|Threshold value for the height of the peak from which it is recognized as a peak (e.g. to be able to filter out noise)|
|__MinTimeBetweenPeaks__ (Single)|Defines the minimum amount of time that must have passed before a peak can be registered again|
## Outputs
|Name|Type|
|----|---|
|__AttackLevel__|System.Single|
|__FoundPeak__|System.Boolean|
|__TimeSincePeak__|System.Single|
|__MovingSum__|System.Single|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
