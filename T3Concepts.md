This sections is WIP. 
# Tooll3 - Basic Concepts

## Working with Operators
_Operators_ are the central building blocks of everything within Tooll. 

Depending on the context we sometimes call _Operators_...
- "Symbols" - if we're referring to the thing they're describing
- "Instances" - if we're talking about the children within an Operator.

Withing the visual programming community terms like "ops", "nodes" or "patches" are also used, which would be synonyms for "Operator". 

The _Symbol_ defines an operator. This includes...

- instances of other Operators and their changed parameters
- connections between these Operator instances
- definitions for inputs and outputs
- descriptions
- animations
- and many other things.

_Operators_ can be nested (I.e. they can container other Operators), they can create code and -- of course -- they can be reused.

If you change any of those all its instances are immediately updated.
- _Instances_ of Symbols (I.e. children within a symbol) are defined by other symbols. The parameters of _Instances_ define how Symbols are used. The [technical details] are more complex but not necessary to understand.


### Operator Names

The names of Operators are special, because internally they're full featured C# classes. That might sounds scary, but as an artist without development background you are unlikely to notice any of that. There is one exception though: Because we use the Operator title as a class name it must not contain spaces or special characters, and it must not start with a number. We recommend names starting with an upper case character.

- `MyFirstDemo` - ✔Perfect
- `myDemo` - 🤔 - would work but does not follow the naming convention
- `My Demo`  - 🚫 spaces are not allowed
- `My/Demo`, `My Demö` -  🚫 special characters are not allowed
- `1stProject` -  🚫 must not start with a number



You will find the definition of all Symbols in the folder `Types/Operators/`. Notice how each definition contains of 3 files:
- `.cs` - includes the c# code
- `.t3` - is definition of all children, connections and animations
- `.t3ui` - contains information that makes a symbol human readable but is not required when [exporting a project as executable](export).


### Namespaces

Each operator has a _Namespace_. This attribute is important because it defines where the Operator will be stored withing Tooll3's operator database and is used for grouping Symbols within the Operator tree that you seen under AppMenu -> Add. 

<img src= "https://user-images.githubusercontent.com/56783893/176657583-df678f2d-3ca7-419d-b3a4-8abb3812a7d8.png" width="30%">


Please follow the following guidelines:

- levels should be separated by a "." character
- levels should start with a lower case character
- levels must not contain spaces or special characters
- You can use an underscore "_" prefix to flag namespaces as internal (I.e. not relevant to other users.)

We recommend the following naming convention for your projects: `user.johnDoe.project1`. This will make it easy to find your projects and migrate them between Tooll-installations. You can edit the namespace when creating new Operator symbols or in the [Parameter-Window](T3UserInterface#parameter-window)

<img src= "https://user-images.githubusercontent.com/56783893/176657103-56ba1b2b-d7ce-4663-ad6a-587e57159c46.png" width="50%">

We recommend following this guideline
- `lib.*` - core operators that can and should be reused by other projects.
- `examples.` - tested examples that show how to use operators. Tooll automatically uses the Symbol-name to link Operators to examples. Thus [Blob] will automatically show a link to [BlobExample] that you can study.

<img src="https://user-images.githubusercontent.com/1732545/174810498-72b0defe-506b-4190-a578-b80fc394ca33.gif" width="25%">

### Descriptions
We highly recommend to add short descriptions to all Operator-Symbols. If available this inline documentation will display where ever possible and also improve searching for Operators by synonyms.

### GUIDs
You might have notices that Tooll works a lot with numbers like these `723cd13e-0ca0-4995-a80b-a3b616400997`. These numbers are so called random unique identifiers. Tooll uses these identifies extensively for referencing between objects. This allows us to rename symbols or its parameters without breaking anything! You can read more about GUIDs on [Wikipedia](https://en.wikipedia.org/wiki/Universally_unique_identifier).

------

## Resources
TDB

## Presets
TDB

# Using Tooll
TDB

## Building content
TDB
## Animating things
TDB
## Create new operators
tbd

------

## Backups

By default Tooll saves backups every 3 minutes. 
(You can change the interval in the Settings window). 

### How to restore a backup

All backups are saved in the folder `.t3/backup`. Each of these Backups is a complete copy of all your Operators and Settings packed as a Zip archive. To restore it...

1. Close Tooll
2. Find the a latest backup file
3. Extract the folder
4. Copy the contents of the folder `Operator/Types/` to your copy of Tooll (e.g. `Operator/Types/`)
5. Restart Tooll.

------

## Performance 

Tooll uses realtime rendering and an Library called [Dear ImGui](https://github.com/ocornut/imgui) to render its user interface. For many reasons the user interface refresh rate is directly synced to the content rendering. This means, if your scenes are too slow to rendering withing 16ms Toolls user interface will become less responsive. In extreme cases it might become unusable.

Tooll3 is a very powerful application this means in many places with can't (and don't want to) limit quality settings. If you wanna render 10 millions points, you can if you have the graphics card for it. If you don't well... tooll will run slow.

### Optimizing Render Performance

There is on one silver bullet. Typical bottlenecks could be:

1. **Fillrate**: Drawing many large particles on top of each other performance is slow. On my GTX2070 I can fill a 1080p buffer roughly 100 times.
2. **RenderTarget sizes**: I personally recommend to always start with your target resolution (e.g. 1080p) in the Output window resolution selector in the [Output window](T3UserInterface#output-window). Frequently the impact is not as drastic as your might expect.
3. **Sample counts**: Many image operators like [Blur](lib.img.adjust.Blur) sample the impage many times to get a smooth gradient. Sample counts of 50 are typically okay. Frequently you need much less. Sometimes 200 or more is justified.
4. **RenderTarget.MultiSampling**: As a default we enabled 4xMSAA. Changing setting this on complex scene (e.g. with millions of lines) will have an considerable performance impact.
5. **Lots of RenderTargets**: If possible reduce the number of "magenta" Ops and try to replace them with "cyan" command Ops.
6. **Changing Buffer sizes**: Animating the size of buffers is much(!) slower than changing it's content. It should be fine for counts below 100.000. Above it might have a significant performance impact.
7. **Draw calls**: Rendering objects with individual draw calls (e.g. by using [Loop](lib.exec.Loop)) is extremly slow. Loop counts with more the 1000 iterations are unlikely to run in realtime.
8. **Multiple displays**: Your display setup can have a severe impact on render performance. Some tips:
  - In windows "Display" settings make sure that all displays use the same scaling. Set a "custom scale factor" if in doubt
  - Make sure non of your windows are overlapping display boundaries.
  - Sometimes I had to restart my machine to align this.

Don't make any assumptions -- measure! Graphic pipelines are extremely complex highly optimized. Here are some false friends (or myths)

1. The difference between power of two and arbitrary texture resolutions (e.g. 256x256 vs. 100x100) is (for the most part) neglatable.
2. Generating MipMaps is very cheap.
3. 



Some tips:
1. Disable frame-sync by clicking the performance graph in [application header](T3UserInterface#appplication-header)
2. Disable parts of your render graph and compare the impact of various aspects.
3. Be aware that showing complex graphs in graph window also have a consinderable performance impact.




------

## File structure

Tools directory structure is work in process and is likely to change in the future. At the moment here is a list of relevant directories and their purpose.

- `Operators/` - 
  - `Types/` - The database of all defined Operators

- `Resources/` - Contains all resources used by tool. It should follow the structure defined by operator [namespaces](#namespaces).
    `lib/` - resources like shaders
    `common/` - some common resources that can be used in by all projects.
    `fonts/` - fonts used by Tooll (see [How to generate fonts])
    `user/` 
      `<yourname>/` 
        `<yourproject1>/` - You should store project related resources likes images here.

- `.t3/` - your personaly settings and temporary files
    - `backup\` - This is very [backups]  are saved every 3 minutes. 
    - `layouts\`
    - `log\`
    - `screenshots\`
    - `Temp\`

- `.Variations/` - Contains [Presets](#presets) and snapshots for Operators
- `Export/` - 
- `Install/` - 
- `Render/` - 
- `Resources/` - 

The following directories are only relevant for developers:

- `.git/` - contains the source code version control (only for devs)
- `Core/` - project for Tooll's core data storage features
- `T3/` - project for Tooll Editor UI.
- `Player/` - a project that builds the stand alone exectable player.
- `DdsImport/` - a project that builds a helper to load images in the DDS format
- `CoreTests/` - 
- `OperatorTests/` - a project to do automatic testing. Not in use.
- `StartT3/` - a project that builds Operators assembly updater.

The following are temporary folders and can be ignored:
- `t3.wiki/` - a local copy of the documentation
- `.idea/` - settings for the Rider IDE
- `.vs/` - settings for the VisualStudio IDE
- `packages/` - a cache for .net packages that are required to build Tooll
- `Debug/` - 
