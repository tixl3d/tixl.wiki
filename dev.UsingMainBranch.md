Switching from dev to main-branch might come with some hickups.


## Steps

- Switch branch with Rider or Fork
- Pull with rebase
- Rider -> Build -> Clean Solution
- Clear all obsolete compilation directories (e.g. `bin/` or `obj/`)

## Pitfalls

when trying to build you get the following build warning:

```
CONSOLE: A compatible .NET SDK was not found.
CONSOLE: Requested SDK version: 8.0.204
CONSOLE: global.json file: C:\Users\pixtur\dev\tooll\t3\global.json
CONSOLE: Installed SDKs:
CONSOLE: Install the [8.0.204] .NET SDK or update [C:\Users\pixtur\dev\tooll\t3\global.json] to match an installed SDK.
CONSOLE: Learn about SDK resolution:
CONSOLE: https://aka.ms/dotnet/sdk-not-found

1>ImguiWindows.csproj: Warning  : Unable to locate the .NET SDK version '8.0.204' as specified by global.json, please check that the specified version is installed.
1>Microsoft.NET.Sdk.DefaultItems.targets(128,5): Error NETSDK1141 : Unable to resolve the .NET SDK version as specified in the global.json located at C:\Users\pixtur\dev\tooll\t3\global.json.
```

As the error explains this is probably because you installed not precisely the correct .net version.
You can list the installed versions by opening a command prompt (e.g. tapping WIN-key and search cmd) and running the following command:

```
dotnet --list-sdks
```

```
Microsoft Windows [Version 10.0.19045.4291]
(c) Microsoft Corporation. All rights reserved.

C:\Users\pixtur>dotnet --list-sdks
5.0.302 [C:\Program Files\dotnet\sdk]
6.0.302 [C:\Program Files\dotnet\sdk]
6.0.401 [C:\Program Files\dotnet\sdk]
8.0.200 [C:\Program Files\dotnet\sdk]
8.0.201 [C:\Program Files\dotnet\sdk]
8.0.300 [C:\Program Files\dotnet\sdk]

```



You can then compare this with the version named in `\t3\global.json`, which might look something like this:

```
{
  "sdk": {
    "version": "8.0.204",
    "rollForward": "latestPatch",
    "allowPrerelease": false
  }
}
```

