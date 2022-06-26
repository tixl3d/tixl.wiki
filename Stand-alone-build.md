## Introduction

To understand why this is not as straight forward, we have to understand how Operators are build into an assembly: The Operators-assembly is one of the three major parts of the t3-solution (the others are _Core_, _T3_, and _Player_). This assembly contains all classes defined by operators symbols. Whenever you combine operators or change it's inputs, this Operators-assembly will rebuild on the fly.

While tooll is running this will happen in memory. But on the next start the operators.dll has to be recompiled. That's what the IDE does for you, when you start the t3-project: _Operators_ is one of its dependencies, so it will be rebuild.

Rebuilding Operators.dll

We don't necessarily need an IDE like visual studio to rebuild Operators.dll. In fact, when exporting a player, T3 does just that: it generate as subset of the required ops for you project and builds a new operator.dll into the `Export/` directory.

Now for the tricky parts: 

- Operator.dll can't be written, while its being used - so we need a stand alone executable that does this job before starting tooll.
- To correctly build the operators.dll that is usable for t3-editor, the compiler needs some additional references -> currently we are resolve these by using a "Reference" operators.dll.
- Assembly versions, targets frameworks and architecture must match precisely
- For building we need quite a lot of dependencies, which makes the t3 directory rather polluted. With .netcore defining additional sub folders for assemblies is no longer supported.

In the feature branch https://github.com/still-scene/t3/tree/feat/standalone-runner we are exploring how to address this issues.

Frequently compilation fails with zero file size. No error or warning
→ It would be great to catch these!

Make sure that `StartEditor.deps.json` is complete.


## Steps to setup stand-alone build folder

1. Rebuild Solution
1. Create empty folder called `T3Editor` 
2. Rebuild solution in Release mode
3. Copy..
    1. /Resources → /Resources
    2. /T3/Fonts → /T3/Fonts
    3. /.t3 →  /.t3
    4. /Operators/Types → /Operators/Types
    5. /T3/bin/Release/net5-windows/* → .
    6. /Starter/bin/Release/net5-windows/* → .
    7. /T3/bin/Release/net5-window/Operators.dll* → Operators_Reference.dll
4. Create Start-Bat

Needs fix:
- Building with player
- Create shell command to do this
- Sort out Resources automatically

## first proof-of-concept:
https://github.com/still-scene/t3/releases/tag/v3.2.0


## Pitfalls

Make sure that the nuget assembly version match precisely between projects

Notice how Starter and Operators reference two different version of NAudio.Midi...

![image](https://user-images.githubusercontent.com/1732545/175813221-f37b8421-f577-40d7-a61f-e0855a87bc98.png)

... which will result in the following error when compiling operators.dll

```
Debug: @@@ asm: NAudio.Midi, Version=2.1.0.0, Culture=neutral, PublicKeyToken=e279aa5131008a41
Debug: Failed: System.IO.FileNotFoundException: Could not load file or assembly 'NAudio.Midi, Version=2.1.0.0, Culture=neutral, PublicKeyToken=e279aa5131008a41'. The system cannot find the file specified.
File name: 'NAudio.Midi, Version=2.1.0.0, Culture=neutral, PublicKeyToken=e279aa5131008a41'
   at System.Reflection.RuntimeAssembly.InternalLoad(ObjectHandleOnStack assemblyName, ObjectHandleOnStack requestingAssembly, StackCrawlMarkHandle stackMark, Boolean throwOnFileNotFound, ObjectHandleOnStack assemblyLoadContext, ObjectHandleOnStack retAssembly)
   at System.Reflection.RuntimeAssembly.InternalLoad(AssemblyName assemblyName, RuntimeAssembly requestingAssembly, StackCrawlMark& stackMark, Boolean throwOnFileNotFound, AssemblyLoadContext assemblyLoadContext)
   at System.Reflection.Assembly.Load(AssemblyName assemblyRef)
   at StartEditor.Program.CompileSymbolsFromSource(String exportPath, String[] sources) in C:\Users\pixtur\dev\tooll\t3\Starter\Program.cs:line 86 Could not load file or assembly 'NAudio.Midi, Version=2.1.0.0, Culture=neutral, PublicKeyToken=e279aa5131008a41'. The system cannot find the file specified.
```





