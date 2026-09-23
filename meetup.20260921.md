# TiXL Meetup 2026-09-21 / Output System, Projector Calibration & Compute-Shader Point Ops
[← Prev](meetup.20260907) | [Next →](meetup.20261005)

A 3h58m TiXL developer meet-up: a long walkthrough of the new output system — central outputs bound to displays, slices, physical surfaces measured in metres, straightening a venue photo and calibrating a projector from reference points, a full floor plan with pixel map for an immersive show — plus the new machine-learning beat detection, then a community half on planning a field-driven quadtree effect, dissecting a compute-shader point operator as a template, 3D text curves and fixing their broken tangents.

[![Introduction](https://img.youtube.com/vi/Lbgxw2cNAB0/maxresdefault.jpg)](https://www.youtube.com/watch?v=Lbgxw2cNAB0)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0) 📝 Warm-up: a scrolling text wipe (TileableNoise, DirectionalBlur, AnimVec2)
- [9:30](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=570s) 📝 A small test scene to route to an output (LoadObj, AdvancedFeedback, DetectEdges)
- [11:07](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=667s) 🆕 Retiring pinning, fixed resolutions and the screen manager
- [13:25](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=805s) 🆕 Central outputs: content bound to a display keeps rendering
- [16:05](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=965s) 🆕 Exporting without a wrapper op, and one render pipeline for player and editor
- [18:42](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=1122s) 📝 The setup view: board, flow outliner, several setups per composition
- [20:15](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=1215s) 🧠 Content, surfaces, outputs, machine-local bindings — and free mirroring
- [24:04](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=1444s) 🆕 Resolution flows: display changes, smart 0×0 canvas, RenderTarget overrides
- [29:31](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=1771s) ⚠️ Stretched content on a display, and rescaling it in output mode
- [31:37](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=1897s) 📝 Two side-by-side displays from one double-wide output and slices
- [35:27](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=2127s) 🆕 The board in metres: floor line, prop figure, physical surfaces
- [37:32](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=2252s) 📝 Mapping content onto surfaces, and simple corner-pin keystoning
- [41:44](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=2504s) 🍿 Watching the projection live through a webcam (VideoDeviceInput, RemapColor)
- [44:53](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=2693s) 🆕 Reference photos: trace a surface, straighten it, give its lines real lengths
- [50:53](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=3053s) 📝 A band chase on one curtain (LinearGradient, Steps) via a slice region
- [56:05](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=3365s) 🍿 Calibrating a projector by dragging reference points onto the real thing
- [1:06:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=3960s) 🍿 Second try on a small table — and this time the mapping fits
- [1:16:30](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=4590s) 🎯 An immersive venue: scaling the LPM Rome floor plan and tracing its walls
- [1:25:10](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=5110s) 📝 An NDI output at the venue's full pixel map; naming the wall patches
- [1:30:15](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=5415s) ⚠️ Previewing the mapping, and a projector-cam draw stage that isn't ready
- [1:35:30](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=5730s) 💬 Feedback round; setups stored in the project's Meta/Setups folder
- [1:41:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=6060s) 🍿 Immersive test content: tori on radial points as an equirectangular room
- [1:44:05](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=6245s) 💬 Knowing the physical space beats rebuilding it with nodes
- [1:47:18](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=6438s) 🎯 Roadmap: projector blending, masks, warp points, brightness correction
- [1:52:30](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=6750s) 💬 The board as a thinking canvas; calibrating lasers and LED strips
- [1:56:30](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=6990s) ⚠️ Please test it; old demos need a central output, and the two export modes
- [2:00:20](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=7220s) 📝 Switching scenes on a bound output (PickTexture) and NDI inside the setup
- [2:06:46](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=7606s) 🆕 Machine-learning beat detection: a 12 MB CPU model, live test and pitfalls
- [2:16:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=8160s) 💬 Q&A: moving an effect between the feedback and post stages
- [2:19:20](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=8360s) 💬 A field-driven quadtree subdivision effect
- [2:23:24](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=8604s) 🧠 Cells as points: a grid, a field picking the level, separator points
- [2:32:36](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=9156s) 📘 CollapseVertices and SubdivisionStretch as existing analogues
- [2:36:27](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=9387s) 🧠 Why sparse point buffers are cheap, and why compacting needs a readback
- [2:38:11](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=9491s) 📝 Duplicating SelectPointsWithSDF as a template, not CustomPointShader
- [2:42:36](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=9756s) 🛠️ Dragging a symbol into another namespace or project
- [2:44:13](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=9853s) 🧠 Anatomy of a compute-shader point operator
- [2:48:46](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=10126s) 📝 Editing the .hlsl in VS Code with HLSL Tools
- [2:56:01](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=10561s) 🧠 register(bN) slots, connection order and the field's injected code
- [3:01:35](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=10895s) ⚠️ Image fields need their samplers; sampler states and point sampling
- [3:07:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=11220s) 📝 Snapping point positions to a raster from a shader parameter
- [3:14:46](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=11686s) 🧠 Sampling the field per point, and log2 subdivision levels
- [3:18:20](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=11900s) 📝 NaN scale as the separator flag
- [3:20:42](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=12042s) 🧠 Spatial hashing, top-down vs. bottom-up, and when the CPU wins
- [3:29:30](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=12570s) 🍿 3D text curves: even resampling, inner points and side loops
- [3:34:16](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=12856s) 📝 Rebuilding broken tangents in a CustomVertexShader
- [3:40:43](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=13243s) ⚠️ Why the tangents break: no tangent geometry attribute
- [3:42:32](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=13352s) 🍿 A blendable RepeatAtPoints, and stars from TransformSomePoints
- [3:45:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=13500s) 💬 Deformable 3D text, flat bevels and the straight-skeleton algorithm
- [3:49:00](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=13740s) 🎯 Linux port: the first Vulkan-rendered frame
- [3:50:40](https://www.youtube.com/watch?v=Lbgxw2cNAB0&t=13840s) 💬 Geometry attributes and domains, Houdini-style; wrap-up
