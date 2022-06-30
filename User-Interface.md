# A guide to Tooll3's User Interface
This documentation is Work-in-progress. Tooll's user interface is under development. Many of its core features are refined by now. But we constantly improve details or add new features.

## Main Window
Tooll's _Main_ window shows all the relevant features for editing and animating content. These features are grouped into _Windows_ that can be arranged into different layouts. You can switch between these Layouts with the function keys F1-F10.

### Header

### Graph Window

### Parameter Window

### Output Window

Each output window can be assigned to the output of an Operator, be default this is the current selection. But you can use the 📌 pin icon in the top left corner to permanently assign an operator regardless of the current selection. You can click on the name of the assigned op to focus it in the graph window.

<img src="https://user-images.githubusercontent.com/56783893/176630399-15699bb3-0cf3-43cd-b96e-1a3c83e6d834.gif" width ="50%">







Depending on the type of this op, the window behaves differently:

For images and textures (the pink operators) it works like an image viewer. You can pan with right mouse button and zoom with the mouse wheel. Pressing the Fit button will change to zoom to contain the image. Pressing 1:1 will adjust the zoom to match pixels. Sadly it’s currently not possible to disable the bilinear texture filtering.

For command operators you can change the camera position with the keyboard or (if you have one connected with a Space Mouse).
The following keyboard shortcuts are working:

- A - left
- W - up
- S - Down
- D - Right
- F - Reset view
- E - Up
- X - Down
- C - Center current select 

- Left mouse-button orbit
- Right mouse button panning
- Middle Mouse Button - look around

You can toggle the show gizmo mode to display a grid plane and transform-gizmos: 

![image](https://user-images.githubusercontent.com/1732545/175748831-a1393087-df82-469f-b7f9-5fa8ef74012d.png)

You can use the Camera drop down menu to toggle between different camera modes:

![image](https://user-images.githubusercontent.com/1732545/175748920-e768a336-1ee5-4fbc-86e5-5b2f64462165.png)

- "Camera" uses the first detected camera in the graph for manipulation. if there is no [Camera] op, it will use the output window's viewer camera.
- "Viewer" will always use the output window's viewer camera an bypass all camera in the graph.
- "Viewer Following" - This mode can be useful in complex scenes. In playback the active camera will be used (and animated). But when paused it will use the output's viewer camera with manipulating (and potentially breaking) an animated camera.
- If cameras are present in the current graph they will be listed as further options.

![image](https://user-images.githubusercontent.com/1732545/175749102-10466115-b229-4b54-a0d4-16d41dfd3d7d.png)






You can have multiple output windows and there are a number of predefined Layouts with such a setup.

### Variations Window

### Graph above output mode
You can set the output of an Image operator as the background of the graph window:

<img src="https://user-images.githubusercontent.com/1732545/175720735-b2cfb868-3351-4f06-b777-22dc4465c6b1.gif" width ="50%">

- The keyboard short-cut for this Ctrl+P. 
- You can use the [Clear BG] button in the tool bar to reset this.
- You can then also switch in "window -> Graph over Content" mode  (press Ctrl+F11).

<img src= "https://user-images.githubusercontent.com/56783893/176632134-6e3dd370-8232-403a-974a-0d17b54e54e1.png" width = "20%">











## Working with Operators
Operators are the central building blocks of everything within Tooll. Sometimes we call them "Nodes" or "Op". They can be nested (I.e. they can container other Operators), they can create code and -- of course -- they can be reused.

In theory we also distinguish between Operator _Symbols_ and _Instances_:

The _Symbol_ defines when an operator. This includes...
- all its children
- connections between children
- and parameters of these children are stored in the symbol
- keyframe animations

If you change any of those all its instances are immediately updated.
- _Instances_ of Symbols (I.e. children within a symbol) are defined by other symbols. The parameters of _Instances_ define how Symbols are used. The [technical details] are more complex but not necessary to understand.

Even if a Symbol does not contain obvious code, it needs to be a valid C# class. This will allow tooll to render things faster. For that reason Symbol-Names must not contain spaces or other special characters. `MyOperator` is valid, ~~`My Operator`~~ is not.

You will find the definition of all Symbols in the folder `Types/Operators/`. Notice how each definition contains of 3 files:
- `.cs` - includes the c# code
- `.t3` - is definition of all children, connections and animations
- `.t3ui` - contains information that makes a symbol human readable but is not required when [exporting a project as executable](export).

### GUIDs
- You might have notices that Tooll works a lot with numbers like these `723cd13e-0ca0-4995-a80b-a3b616400997`. These numbers are so called random unique identifiers. Tooll uses these identifies extensively for referencing between objects. This allows us to rename symbols or its parameters without breaking anything! You can read more about GUIDs on [Wikipedia](https://en.wikipedia.org/wiki/Universally_unique_identifier).

### Namespaces
Each Symbol needs to have a namespace like `lib.math.float` or `user.pixtur.experiments`.

Keep in mind that your namespace will look something like this: `user.(your name).(create folder name)`.
Tooll will automatically create the folders.
The folder `user.` is required. It is recommended to use lowercase and no spaces.

<img src= "https://user-images.githubusercontent.com/56783893/176657103-56ba1b2b-d7ce-4663-ad6a-587e57159c46.png" width="50%">

The name and description of your Symbol can be whatever you want.

The namespaces is used for grouping Symbols within the "Add menu" or improving the sorting of the Symbol browser.

<img src= "https://user-images.githubusercontent.com/56783893/176657583-df678f2d-3ca7-419d-b3a4-8abb3812a7d8.png" width="30%">

In the long term we want to use these namespaces to better separate projects and dependencies. For now, it's just a string.


If you want to [export as an executable](https://github.com/still-scene/t3/wiki/export-executables), then you first have to create a Symbol as well.




We recommend following this guideline
- `lib.*` - core operators that can and should be reused by other projects.
- `examples.` - tested examples that show how to use operators. Tooll automatically uses the Symbol-name to link Operators to examples. Thus [Blob] will automatically show a link to [BlobExample] that you can study.

<img src="https://user-images.githubusercontent.com/1732545/174810498-72b0defe-506b-4190-a578-b80fc394ca33.gif" width="25%">

### Descriptions
We highly recommend to add short descriptions to all Operator-Symbols. If available this inline documentation will display where ever possible and also improve searching for Operators by synonyms.


## Secondary Output Window
This window will allow you to output your results in full screen. It will show a pinned Texture2d output:

1. Start Tooll
2. In Graph window create or select an Image operator (e.g. [Blob])
3. In your primary output window...
  - pin the output. 
  - change resolution from "Fill" to "1080p" (or the native resolution of your 2nd display)
4. Windows -> 2nd Render view
5. Switch to full screen

<img src="https://user-images.githubusercontent.com/1732545/174814171-c08514b3-87be-4995-8ceb-3e1e3d2dff8b.gif" width="40%">

You can switch the arrangement of windows on the screens in the Settings window with the "Swap Main and 2nd Windows when full screen" option.

---
## Variations
_add content_

## Working with Midi-Controllers
_add content_

## OSC
_add content_


---

## Relevant Files and Directories
While Tooll is running it's doing a number of things on the file system that might be useful to know:

- `Operators/Types/` - Contains all definitions for Symbols
- `Resources/` - All Assets are organized into categories that should reflect the operator namespaces.

### Auto reloading Resource files
Tooll automatically detects any changes to files within the `Resources`-folder. Whenever a file is being modified it will automatically be updated on the fly: Shaders and c#-classes are recompiled, textures and 3d-files reloaded. 

This super handy for live coding and tweaking your assets: Press save in Blender, Photoshop or Visual Studio -> Instantly see the result in Tooll.

### User files
You find user specific and temporary files in the folder `.t3`. You can you find:

- `.t3/backups/` - Auto-Backup is enabled by default. (You can disable it in Settings-Window.) It will save an archive of the operators folder every 3 minutes.
- `.t3/logs/` - on every run we saving the output of the console window into log files. These can be valuable for debugging and fixing issues.
- `.t3/layouts/`
- `Install/` - contains a number of defaults and dependencies that can be installed by running the `install.bat` script
- `.t3/usersettings.json` - contains all personal settings. You can change most of the in the [Settings Window](still-scene/t3/wiki/user-interface#settings-window).


## Settings Window


## Background information

### Dear ImGUI
To keep the development open for a cross-platform future, Tooll is based on the ImGui library which perfectly matches the requirements for realtime rendering. Although ImGui has many advantages and is a huge improvement over the WPF/XAML we used for tooll.io, it comes with a couple of caveats: Some UI-components might not work just as UI-controls in native windows applications.

Improving the handling of floating panels (windows) is on the top of our roadmap.
