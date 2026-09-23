# TiXL Meetup 2026-09-07 / Geometry Nodes, Output Board & Supercluster Demo
[← Prev](meetup.20260824) | [Next →](meetup.20260921)

A 3h57m TiXL developer meet-up: a first look at the 4.3 CPU geometry nodes (Voronoi fracture, bevel, deferred C# scalar fields, mesh chunks), the rebuilt output-management board with reference-image straightening and manual projector calibration, an Evoke attractor demo, a long tour of the Supercluster demo project with timeline clips, auto-pin, letterboxing and a live sprite-text bug hunt, community laser and AI nodes, and how to pull pitch and velocity out of a loaded MIDI clip.

[![Introduction](https://img.youtube.com/vi/MveQVWb1qsM/maxresdefault.jpg)](https://www.youtube.com/watch?v=MveQVWb1qsM)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=MveQVWb1qsM) 💬 Intro and OBS frame-rate woes
- [4:26](https://www.youtube.com/watch?v=MveQVWb1qsM&t=266s) 🆕 First look at the 4.3 geometry-node system
- [7:36](https://www.youtube.com/watch?v=MveQVWb1qsM&t=456s) 🧠 Why triangle meshes can't be bevelled (CubeMesh)
- [9:29](https://www.youtube.com/watch?v=MveQVWb1qsM&t=569s) 📝 Voronoi fracture from scattered seed points
- [12:06](https://www.youtube.com/watch?v=MveQVWb1qsM&t=726s) 📝 Extruded meet-up text and its fragments
- [16:01](https://www.youtube.com/watch?v=MveQVWb1qsM&t=961s) 📘 Fragments as GPU chunks (DrawMeshChunksAtPoints)
- [16:59](https://www.youtube.com/watch?v=MveQVWb1qsM&t=1019s) 📝 Scattering chunks and a localized SDF explosion
- [19:52](https://www.youtube.com/watch?v=MveQVWb1qsM&t=1192s) ⚠️ Vertex order when converting text curves to meshes
- [23:04](https://www.youtube.com/watch?v=MveQVWb1qsM&t=1384s) 🆕 Per-part attributes and custom C# scalar fields
- [28:42](https://www.youtube.com/watch?v=MveQVWb1qsM&t=1722s) 🧠 Deferred CPU functions and the operators they unlock
- [34:47](https://www.youtube.com/watch?v=MveQVWb1qsM&t=2087s) 📝 RadialPoints as seeds; fracturing a loaded OBJ
- [40:50](https://www.youtube.com/watch?v=MveQVWb1qsM&t=2450s) 💬 Which geometry operators to build first
- [44:52](https://www.youtube.com/watch?v=MveQVWb1qsM&t=2692s) 🆕 Output management rebuilt from scratch
- [46:17](https://www.youtube.com/watch?v=MveQVWb1qsM&t=2777s) 🆕 Outputs, slices and binding to physical displays
- [48:47](https://www.youtube.com/watch?v=MveQVWb1qsM&t=2927s) 🆕 Straightening a venue photo into a to-scale wall
- [53:09](https://www.youtube.com/watch?v=MveQVWb1qsM&t=3189s) 📝 Surfaces, regions and projector anchor points
- [1:01:14](https://www.youtube.com/watch?v=MveQVWb1qsM&t=3674s) 💬 Camera auto-calibration with structured light
- [1:10:43](https://www.youtube.com/watch?v=MveQVWb1qsM&t=4243s) 🛠️ Pixel-accurate surface layouts, snapping, Resolume XML
- [1:15:25](https://www.youtube.com/watch?v=MveQVWb1qsM&t=4525s) 🎯 Multiple setups, machine bindings, Spout and NDI
- [1:17:13](https://www.youtube.com/watch?v=MveQVWb1qsM&t=4633s) 🧠 Bound outputs keep evaluating; slicing one wide output
- [1:20:57](https://www.youtube.com/watch?v=MveQVWb1qsM&t=4857s) 💬 A 16-output analog splitter box for CRT walls
- [1:26:04](https://www.youtube.com/watch?v=MveQVWb1qsM&t=5164s) 🍿 An Evoke demo from chaotic attractors and feedback
- [1:31:41](https://www.youtube.com/watch?v=MveQVWb1qsM&t=5501s) 💬 Camera keyframing pains: Damp, PerlinNoise, BlendCameras
- [1:33:35](https://www.youtube.com/watch?v=MveQVWb1qsM&t=5615s) 📘 MoveToSDF before and after the simulation
- [1:35:25](https://www.youtube.com/watch?v=MveQVWb1qsM&t=5725s) ⚠️ An animator that seemed frozen — how to report it
- [1:44:12](https://www.youtube.com/watch?v=MveQVWb1qsM&t=6252s) 🍿 Supercluster: opening a huge demo project in 4.3
- [1:48:13](https://www.youtube.com/watch?v=MveQVWb1qsM&t=6493s) ⚠️ Custom-shader compile times and the shader-cache fix
- [1:55:57](https://www.youtube.com/watch?v=MveQVWb1qsM&t=6957s) 🆕 Soundtracks become audio clips with a waveform
- [1:58:34](https://www.youtube.com/watch?v=MveQVWb1qsM&t=7114s) 📝 Touring the demo's left-to-right structure
- [2:03:38](https://www.youtube.com/watch?v=MveQVWb1qsM&t=7418s) 🛠️ Shift+K auto-pin and curves below the dope sheet
- [2:07:00](https://www.youtube.com/watch?v=MveQVWb1qsM&t=7620s) 📘 SliceViewPort as a cheap letterbox
- [2:11:18](https://www.youtube.com/watch?v=MveQVWb1qsM&t=7878s) 📝 Camera shake on the camera; Paste Values pitfalls
- [2:18:05](https://www.youtube.com/watch?v=MveQVWb1qsM&t=8285s) 📝 Wiring the 4.3 glTF skinning chain (LoadGltfScene)
- [2:25:04](https://www.youtube.com/watch?v=MveQVWb1qsM&t=8704s) 🍿 The Supercluster logo as a modeled 3D SDF scene
- [2:27:17](https://www.youtube.com/watch?v=MveQVWb1qsM&t=8837s) 📝 Wrapping an animation into a TimeClip and retiming it
- [2:33:06](https://www.youtube.com/watch?v=MveQVWb1qsM&t=9186s) ⚠️ TextSprites drops the last character — a live bug hunt
- [2:40:36](https://www.youtube.com/watch?v=MveQVWb1qsM&t=9636s) 🛠️ Symbol aliases, Shift+L slow play, bar-snapped loops
- [2:45:16](https://www.youtube.com/watch?v=MveQVWb1qsM&t=9916s) 📘 CustomPixelShader with an environment-map input
- [2:47:08](https://www.youtube.com/watch?v=MveQVWb1qsM&t=10028s) 🍿 Inside the Cube-inspired raymarched rooms
- [2:50:23](https://www.youtube.com/watch?v=MveQVWb1qsM&t=10223s) 🛠️ Hold T to scrub; blend chains and retained buffers
- [2:54:03](https://www.youtube.com/watch?v=MveQVWb1qsM&t=10443s) 🆕 Exporting the player: title, author and fast startup
- [2:59:26](https://www.youtube.com/watch?v=MveQVWb1qsM&t=10766s) 🍿 SDF modeling in Blender with a modified Chisel plugin
- [3:03:19](https://www.youtube.com/watch?v=MveQVWb1qsM&t=10999s) 🍿 Laser output: treating the laser as a camera
- [3:13:28](https://www.youtube.com/watch?v=MveQVWb1qsM&t=11608s) 🍿 AI nodes: StreamDiffusion, depth and mesh-to-SDF
- [3:18:06](https://www.youtube.com/watch?v=MveQVWb1qsM&t=11886s) 🆕 Locking nodes for unattended installations
- [3:22:25](https://www.youtube.com/watch?v=MveQVWb1qsM&t=12145s) 🛠️ Restoring a project from automatic backups
- [3:24:19](https://www.youtube.com/watch?v=MveQVWb1qsM&t=12259s) 🍿 An AI agent driving TiXL over the debug port
- [3:30:05](https://www.youtube.com/watch?v=MveQVWb1qsM&t=12605s) 🧠 MidiClip: one channel per note, and remapping a range
- [3:38:16](https://www.youtube.com/watch?v=MveQVWb1qsM&t=13096s) 📝 Simulating MIDI clip data into MidiInput
- [3:47:03](https://www.youtube.com/watch?v=MveQVWb1qsM&t=13623s) 💬 Clip data as a float list; Max MSP dictionaries
