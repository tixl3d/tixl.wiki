## Introduction

To understand why this is not as straight forward, we have to understand how Operators are build into an assembly: The Operators-assembly is one of the three major parts of the t3-solution (the others are _Core_, _T3_, and _Player_). This assembly contains all classes defined by operators symbols. Whenever you combine operators or change it's inputs, this Operators-assembly will rebuild on the fly.

While tooll is running this will happen in memory. But on the next start the operators.dll has to be recompiled. That's what the IDE does for you, when you start the t3-project: _Operators_ is one of its dependencies, so it will be rebuild.

Rebuilding Operators.dll

We don't necessarily need an IDE like visual studio to rebuild Operators.dll. In fact, when exporting a player, T3 does just that: it generate as subset of the required ops for you project and builds a new operator.dll into the `Export/` directory.

Now for the tricky parts: 

- Operator.dll can't be written, while its being used - so we need a stand alone executable that does this job before starting tooll.
- Assembly versions, targets frameworks and architecture must match precisely
- For building we need quite a lot of dependencies, which makes the t3 directory rather polluted. With .netcore defining additional sub folders for assemblies is no longer supported.

In the feature branch https://github.com/still-scene/t3/tree/feat/standalone-runner we are exploring how to address this issues.

Frequently compilation fails with zero file size. No error or warning
→ It would be great to catch these!

Make sure that `StartEditor.deps.json` is complete.


## Steps to setup stand-alone build folder

1. Create empty folder called `T3Editor` 
2. Rebuild solution in Release mode
3. Copy..
    1. /Resources → 
    2. /T3/Fonts → 
    3. /.t3 →  
    4. /Operators →
    5. /T3/bin/Release/net5-window/* →
    6. /StartEditor/bin/Release/net5-window/* →
    7. /T3/bin/Release/net5-window/Operators.dll* → Operators_org.dll
4. Create Start-Bat

Needs fix:

- Building with player
- Create shell command to do this
- Sort out Resources

