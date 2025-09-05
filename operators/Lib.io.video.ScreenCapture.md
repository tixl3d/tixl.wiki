#  __ScreenCapture__
in [Lib.io.video](lib)

___

Loads and renders the content of the entire screen, similar to screen capturing software like OBS (Open Broadcaster Software).

Useful combinations: Can be rendered to a file/image sequence within TiXL's 'Render To File' window to make a recording of TiXL's UI.
Can be combined with [ScreenCloseUp] to make it look like the monitor is being filmed with a real camera.
Can also be used to add 2D effects on the captured image like [Pixelate], [SortPixel], etc.

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__ScreenIndex__ (Int32)|Defines which screen is recorded (e.g., for multi-monitor systems)|
|__TimeOut__ (Int32)|Defines the timeout|
## Outputs
|Name|Type|
|----|---|
|__TextureOutput__|T3.Core.DataTypes.Texture2D|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
