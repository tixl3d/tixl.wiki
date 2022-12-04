#  __SetSpeedFactors__
in [lib.io.time.vj](lib)

___

Speed factors are multiplied to most animation operators like [AnimValue] and [Counter].

This is an extremely powerful method to adjust the pace of visuals while staying beat synced.

In NormalizedRates mode...
- ...0.5 means neutral (factor 1). 
- ...lower means slower: 1/2 1/4 1/8 1/16 frozen
- ...larger means faster  x2 x4 x8 x16 x32

SpeedFactorA is applied to:
[Counter]

SpeedFactorB is applied to:
[AnimValue]
[AnimVec2]
[AnimVec3]

To keep things flexible it supports Image and Commands types (but not crossing between them).

___

## Outputs
|Name|Type|
|----|---|
|__OutputCommand__|T3.Core.DataTypes.Command|
|__Output__|SharpDX.Direct3D11.Texture2D|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Commands__|T3.Core.DataTypes.Command|Required|
|__Texture__|SharpDX.Direct3D11.Texture2D||
|__SpeedFactorA__|System.Single||
|__SpeedFactorB__|System.Single||
|__ApplyAs__|System.Int32||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
