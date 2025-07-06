# Working with the Timeline

Below each *Graph Window* is a Timeline. You can toggle its visibility in *Application Menu* -> *View* -> *Timeline*.

Some of its properties can be controlled by the graph's tool bar:
- The **playback settings** control some details like the current soundtrack
- The **Timeline format** toggles the raster between bars, seconds or frames (see below)
- The **Loop playback** toggle shows the loop (or work area)
- The with **Dope/Curve** toggles between the two primary modes.

## Controlling playback time

You can scrub the time at the lower shaded section of the timeline. (in the upper area dragging will select objects like keyframes and time clips).

You can use these keyboard short cuts...
- Shift to **snap to the bar-raster** or other timeline elements.

- `Space` to toggle playback
- `Home` to jump to the beginning.
- `L` to play
- `L` again to play faster
- `J` to play backwards
- `J` again to play backwards faster
- `K` to stop
- `.` and `,` to jump the next and previous keyframes
- `Shift`+ `<-` and `->` to step with 30ms increments


### Snapping

In the background you'll notice the **time raster**. You can switch between,...
- **Bars** (using the current project's BPM-rate)
- **Seconds**
- **F30 and F60 Frames**

By default dragging time eleements will snap only to the **bar** raster. You can zoom in to snap to finer resolutions (with beats and ticks) or out (with bars, measures, phrases).

Hold `Shift` to avoid snapping.

You can adjust the timeline raster density in the *Settings*.

## Working with the Dope Sheet

The drop sheet view will display the keyframes of the currently selected operators. 

### Adding and editing Keyframes

You can add keyframe animations in the *Parameter Window*: click on the parameter input while holding the `Alt` key to insert the first keyframe:

![alt text](images/anim-8.gif)

After a parameter is animated you can...
1. **insert new keyframes** by modifying values 
2. **toggle keyframes** by pressing the keyframe indicator in the parameter window
3. adjust the keyframe interpolation with the context menus
4. adjust keyframe values by selecting a single keyframe
5. insert keyframes by holding `Alt` and clicking on animation curve.


To **remove an animation**, either...
- remove all keyframes 
- reset the parameter by clicking on the parameter name in the *Parameter window*.

### Displaying keyframes

Be default, on the keyframes of selected operators will be shown in the timeline. You enable the *Keep animated parameters visible* option in toolbar:

![alt text](images/image-9.png)

This will keep the parameters visible. If there are too many parameters display, press `Ctrl`+`Shift`+`K` twice to clear the list.

### Scale keyframe animation speed

To slow or speed up an animation:

1. select some keyframes
2. hold Alt to show the stretch indicators at the bottom
3. Drag the stretch indictors:

![alt text](images/anim-9.gif)

### Keyframe parameters

In the context menu you can switch between different interpolation modes. To control tangents, switch between the *Curve* and *Dope sheet* mode.

### Inserting animation increments

You can insert **incremental keyframes** by pressing `Shift+C`. This will insert a new keyframe with its value incremented by 1 at the current time.

This can be useful for adding *step markers* while listening to a soundtrack. E.g. you could...

1. Add a soundtrack to your project.
2. Press `home` or go the the beginning of your timeline
3. Create a [Value] operator and animate its parameter in *Parameter window* (see above) and change its interpolation mode to *Constant*.
4. Press `Space` or `L` to start playback back
5. Press `Shift`+`C` on beats or keys of your soundtrack. This will insert many new keyframes with values 1,2,3,4 etc.
6. Not connect [HasValueChanged] and [TriggerAnim] or other operator to use this timing...

To recompute the keyframe values (e.g. after you inserted or deleted some keys) you can...

1. `Shift`+Click on the keframe row to select all keyframes
2. The use *Recount values* from the context menu.

### Working with Time Clips

The output of some operators like [VideoClip] or [TimeClip] are defined as "time clipping" outputs. This means, that these operators are only evaluated if the current playback time is withing their *Clip Time*. Otherwise they will be ignored as if they would be disabled.

If a composition has any time clips the timeline will display a *Time clip area* above the *Dope sheet*.

The primary flow operator to use this is [TimeClip]. It splits the evaluation flow so that you can have sub-scenes that are only rendered while playback is with their time.

You can then combine these clips with a [Group] like the in this example:

![alt text](images/anim-4.gif)

The evaluated time clip will be highlighted.

### Time clips need to be connected

⚠Careful: Clips that are not connected will never be rendered unless they in are selected directly in the output window. TiXL will fade out these ops and add a "Not Connected?" warning in there tooltip:

![inactive clip](images/image-7.png)

### Editing Time clips

You can drag one or multiple time clips with the left mouse button. The will snap...
- to the time line raster if it's in *Bars* mode.
- to other time clips
- to the current playback time
- to other keyframes
- to the loop area, if it's active.

You can disable snapping by holding shift.

You can rename clips by pressing *Return*.

### Time clip Layers

You can drag time clips **vertically** to add more layers if required. These are not related to rendering order though, so that name is slightly misleading.

> [!NOTE]
> The rendering order (e.i. the order in which they are evaluated) is defined by the connection in the group on the right. The vertical layer order has no effect.

> [!NOTE]
> TiXL will distribute overlapping time clips into separate layers.

You can hold `Ctrl`+`Shift` while dragging vertically to avoid dragging the time and only adjust the layer index.



### Time Remapping

A extreme advanced feature is time remapping. This is similar to [SetCommandTime], in that of the sub group left of the time clip the time speed and source and remapped.

Consider the following example:

![alt text](images/anim-6.gif)

Here the second time clip remaps the source time with a speed of 500%. This is indicated by the red bottom bar of the clip:

When you select a single time clip the remapping is illustrated by the two curved lines, show the mapping between the clip time to the source time at the bottom:

![alt text](images/image-8.png)

There are multiple ways to edit the time remapping:

1. Drag clip start and end times while holding the Alt-Key
2. *Slip*-drag the source region by dragging inside of the clip while holding Alt+Ctrl. 
3. Select clips and select "Edit clip times" from the context menu (see below)
4. Select clips and select *Clear time stretch* to align the source region with the clip region.

> [!NOTE]
> Working with remapped time can be extremely confusing, especially when editing keyframe animations.
> You should carefully consider, if this complexity is required for your project.











