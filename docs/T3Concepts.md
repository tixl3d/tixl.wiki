This sections is WIP. 


# Working with Operators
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


## Operator Names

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


## Namespaces

Each operator has a _Namespace_. This attribute is important because it defines where the Operator will be stored withing the Tooll3 database. Please follow the following guidelines:

- levels should be separated by a "." character
- levels should start with a lower case character
- levels must not contain spaces or special characters

We recommend the following naming convention for your projects: `user.johnDoe.project1`. This will make it easy to find your projects and migrate them between Tooll-installations.

<img src= "https://user-images.githubusercontent.com/56783893/176657103-56ba1b2b-d7ce-4663-ad6a-587e57159c46.png" width="50%">


The namespaces is also used for grouping Symbols within the "Add menu" or improving the sorting of the Symbol browser.

<img src= "https://user-images.githubusercontent.com/56783893/176657583-df678f2d-3ca7-419d-b3a4-8abb3812a7d8.png" width="30%">


We recommend following this guideline
- `lib.*` - core operators that can and should be reused by other projects.
- `examples.` - tested examples that show how to use operators. Tooll automatically uses the Symbol-name to link Operators to examples. Thus [Blob] will automatically show a link to [BlobExample] that you can study.

<img src="https://user-images.githubusercontent.com/1732545/174810498-72b0defe-506b-4190-a578-b80fc394ca33.gif" width="25%">

### Descriptions
We highly recommend to add short descriptions to all Operator-Symbols. If available this inline documentation will display where ever possible and also improve searching for Operators by synonyms.



## GUIDs
You might have notices that Tooll works a lot with numbers like these `723cd13e-0ca0-4995-a80b-a3b616400997`. These numbers are so called random unique identifiers. Tooll uses these identifies extensively for referencing between objects. This allows us to rename symbols or its parameters without breaking anything! You can read more about GUIDs on [Wikipedia](https://en.wikipedia.org/wiki/Universally_unique_identifier).








# Operator Graphs
TDB

# Resources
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


# File structure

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
