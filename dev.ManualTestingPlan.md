# Manual Testing Plan

## High-Level Smoke Tests

- [ ] Run installer
- [ ] Create new Project
- [ ] Long-Press on Canvas to create [TorusMesh]
- [ ] Open Library and drag [DrawMesh]
- [ ] Connect TorusMesh->DrawMesh
- [ ] Click Output of [DrawMesh] to add [OrbitCamera]
- [ ] Press Tab to create [RenderTarget]
- [ ] Press Tab to create [Layer2d]
- [ ] Select all but Layer2d
- [ ] From graph context menu *Symbol Definition* -> *Combine into new Symbol* as `TestOp`
- [ ] Double click to enter new symbol
- [ ] Press to P Pin [RenderTarget]
- [ ] In Output window click *Screen Shot* icon
- [ ] In Output window click *Render Animation* icon
- [ ] From graph context menu *Add...* -> *Input Parameter* (type:`float` Name:`Test`)
- [ ] Connect [Test»] -> [Layer.Scale]
- [ ] Open *Playback Settings* and add a project soundtrack.

### In Parameter Window

- [ ] Modify `Test` to 1
- [ ] Try Undo/Redo
- [ ] In parameter window context window on `Test` -> *Set as Default*

### Export

- [ ] Exit `TestOp`
- [ ] Select it. Then from graph context menu select `Export as Executable`
- [ ] Explorer window should open with export folder. From there run `Player.exe`

### Unit-Test - Op

- [ ] In editor create [AllTests] op and enter it
- [ ] Select and pin the final [ExecuteTests] op
- [ ] In the Parameter window activate trigger tests -> This will now take 5-20 sec. The output window shows the test results. 
(You can expect some of theses tests to fail or be unstable. You will find the results in `c:\Users\YourUserName\AppData\Roaming\TiXL\Tests`. Search for images ending with `*_FAIL.png` and compare them with the reference images).


