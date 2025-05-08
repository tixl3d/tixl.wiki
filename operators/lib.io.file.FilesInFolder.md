#  __FilesInFolder__
in [Lib.io.file](lib)

___

Scans a folder for all existing files and creates a list that can be used with [PickFromStringList]
It also counts files in a folder and outputs the amount as an integer.

See the example [FilesInFolderExample] and [FadingSlideShow] for what might be a useful combination

Other interesting related ops: [ReadFile] [RequestUrl] [PickStringPart] [WriteToFile] [GetAttributeFromJsonString]

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Folder__ (String)|Defines the selected folger / path|
|__Filter__ (String)|All file names in the specified folder are searched for the string specified here. They are only selected if they match. Examples: .jpg .obj .png .mp4 .txt images- slideshow_ animated_cat-  and so on|
|__TriggerUpdate__ (Boolean)|triggers a scan of the selected folder and filter / filetype|
## Outputs
|Name|Type|
|----|---|
|__Files__|System.Collections.Generic.List`1[System.String]|
|__NumberOfFiles__|System.Int32|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
