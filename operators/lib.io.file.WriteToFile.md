#  __WriteToFile__
in [Lib.io.file](lib)

___

Writes the incoming string into a predefined file on the local disk

Info: This Operator is unable to create files. The file has to exist in order to write something into it. 
Depending on the user and operating system TiXL might need admin privileges.



Also see: [ReadFile] [RequestUrl] [FilesInFolder]

___

## Input Parameters
| Name (Relevancy & Type) | Description                                                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| __Content__ (String)    | Input / definition of the string that is being written into the file saved at the filepath                                                                                                        |
| __Filepath__ (String)   | Path to the file that should be written into<BR/><BR/>Example: <BR/><BR/>Resources\user\YourUserName\FileName.txt<BR/><BR/>will open the FileName.txt and write the incoming string into the file |
## Outputs
| Name            | Type          |
| --------------- | ------------- |
| __Result__      | System.String |
| __OutFilepath__ | System.String |

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
