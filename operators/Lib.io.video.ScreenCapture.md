#  __ScreenCapture__
in [Lib.io.video](lib)

___

Loads and renders the content of the entire screen, similar to screen capturing software like OBS (Open Broadcaster Software).

Useful combinations: Can be rendered to a file / image sequence within TiXLs 'Render To File' Window to make a recording of TiXLs UI. 
Can be combined with [ScreenCloseUp] to make it look like the monitor is being filmed with a real camera.
Can also be used to add 2d effects on the captured image like [Pixelate], [SortPixel] etc.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ScreenIndex__ (Int32)|Defines which screen is recorded (e.g. for multi-monitor systems)|
|__TimeOut__ (Int32)|Defines the TimeOut|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
