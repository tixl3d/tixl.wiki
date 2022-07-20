#  __Time__
in [lib.io.time](lib)

___

The time since last starting the playback. 

The returned Time is always in measured Bars. If you change the BPM rate, one Bar will change it's duration: If you press Play with 120BPM, time will advance by 1 every two seconds. If you change BPM rate to 240, time will advance by 1 every second.

The concept of Time and BPM in tooll is explained in https://youtu.be/AMHE-paaFWE.
___

## Outputs
|Name|Type|
|----|---|
|__TimeInBars__|System.Single|
|__TimeInSecs__|System.Single|
## Parameters
|Name|Type|Relevancy|
|----|---|---|
|__Mode__|System.Int32||
|__SpeedFactor__|System.Single||

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
