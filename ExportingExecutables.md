Video tutorial [here](https://youtu.be/oW-TuDdLExI?t=208).

To export an executable you first make sure that...

1. You're running t3 in release mode.
2. That you correctly rebuild the complete solution (including Player)

If you want to [export as an executable](https://github.com/still-scene/t3/wiki/export-executables), then you first have to create a Symbol as well.

Then...
1. For this your operator needs an Texture2d output.
2. Select the operator (you can try this with [Demo_There]
3. Right click -> Export as Executable
4. Tooll will create a new directory called "Export" (⚠if it already exists it will remove it first) and copy all required resources, the soundtrack, the libraries and the Player.exe there).

![Animation](https://user-images.githubusercontent.com/1732545/175700494-348644a7-a68f-41d9-b6b8-f3cfd8d612a3.gif)


# Some caveats

## Missing resources

Tooll will scan your project operators for string parameters with FilePath property. You this will not work if you...
- dynamically create paths by combining strings
- use [FilesInDirectories]
- Add custom fonts.

In these cases you have to add the files manually to the `Export/Resources/` folder.

## Looking for problems

Look into the `Log/` directory and scan the logfiles for problems.

