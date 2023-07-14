# VScode environment setup

## Requisites

The SDK (.NET) and Windows features requirements are the same as in the visual studio setup

You'll also need the official C# language support [extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)

## Pull t3 code

- In VSCode dashboard, clone this Github repository (`Clone Git Repo...` > `clone from Github` > lookup `tooll3/t3`)
- choose a destination folder, cloning the repo will take a few seconds/minutes, click "Open" when prompted.
- (vscode will likely prompt you about trust you have for the authors, your move)
- Run the install script: Open a shell, hit `cd Install`, and then `.\install.bat`

## Generate tasks.json

(how VScode will trigger builds)

- hit Ctrl+Shift+P, and choose `Tasks: Configure task` > `Create tasks.json file from template` > `.NET Core`
- Reference the solution file among the task arguments, add `"${workspaceFolder}/t3.sln",` after the `"build",` line

## Generate launch.json

(how vscode run what you build in the debugger)

- Open the Debug sidebar (Ctrl+Shift+D), click `create a launch.json file` (under the Run and debug button)
- Choose `.NET5+ and .NET Core` in the pop-up menu.
- This will create and open a `.vscode/launch.json` file at the root of the repo
- VsCode will complain about t3 not being an "active C# project" (because it include several "sub-projects"),
clear this notification as it's hiding the `Add configuration` button.
- Click `Add configuration...`, choose "Launch .NET Core Console App"
- A new section get added among the `configurations` array.
- The `program` field, need to be set reference the correct DLL file:
`"${workspaceFolder}/Editor/bin/Debug/net6.0-windows/T3Editor.dll"` (`net6.0-windows` will vary with your setup/version)

## The player issue

This step is not mandatory, but t3 will complain about being unable to export to .exe upon start.

This is due to vscode building the Debug version of each sub-project only, and we need the release build 
of the Player (so it can generate a lighter (and more realistic) exe file from this context).

Build it manually, open a console at the root of the repository, and run these commands:

```ps
cd Player
dotnet build -c Release
```

## You're done, congrats

You can now hit F5, vscode should successfully build the entire project, and launch it
