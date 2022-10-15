On this page pixtur collects his thoughts on this topic:


Basically this line enables docking:
```
ImGui.GetIO().ConfigFlags |= ImGuiConfigFlags.DockingEnable;
```

This should be enabled:
```
io.ConfigDockingWithShift = false;
io.ConfigResizeWindowsFromEdges = true; 
```
> Tends to be suitable for applications where the majority of windows will be always docked because moving floating window is rare and therefore the overlay is not visually noisy.


## Documentation and resources:
- [Main documentation an introduction](https://github.com/ocornut/imgui/issues/2109#issuecomment-425974856)

## Questions / Need to test:
- How would we implement the graph over content mode? Disable docking on the fly? is this even possible?

## Styling
- [x] Change splitter color from gray to black?
- [ ] Change active window title bar color
- [ ] Outline active window with highlight color 

### API / DockSpace()

## Good to know:
There is a ImGuiWindowFlags_NoDocking to disable the ability for a window to be involved in docking. Menus, popups etc. are not dockable by default.


> Using some combination of flag ImGuiDockNodeFlags_PassthruCentralNode (WAS ImGuiDockNodeFlags_PassthruDockspace) you can make the central node invisible and inputs pass-thru. See the Demo>Dockspace options for details and https://github.com/ocornut/imgui/issues/2109#issuecomment-426795391.




____

For later references:

- [Notes on implementation of multiple viewports](https://github.com/ocornut/imgui/issues/2109#issuecomment-425974856)
- [Main Issue-Topic for MultipleViewports](https://github.com/ocornut/imgui/issues/1542)

