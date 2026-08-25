# TiXL Meetup 2026-07-13 / Custom Shaders, Custom Mesh Drawing & the 4.2 Release
[← Prev](meetup.20260629) | [Next →](meetup.20260727)

A 3h55m TiXL developer meet-up with live Q&A, deep in the custom-shader family: fixing the raymarch perspective-shift and SortPoints bugs, an extended live tour of the new customizable mesh drawing (distance fields, point attributes, lights, image inputs), the 4.2 release with automatic backups and crash recovery, and a roadmap talk covering glTF character animation, reroute nodes and a future shader graph.

[![Introduction](https://img.youtube.com/vi/fFpMpa7qTB4/maxresdefault.jpg)](https://www.youtube.com/watch?v=fFpMpa7qTB4)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=fFpMpa7qTB4) 📝 Warm-up: image-driven points (PointsOnImage, RandomizePoints)
- [3:07](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=187s) 🛠️ Creating presets from the parameter area; pinned thumbnails
- [6:29](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=389s) 🧠 Lens shift: why an off-axis projection is almost free
- [8:31](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=511s) 🧠 Fixing the raymarch perspective-shift artifact (fragment-stage rays)
- [15:59](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=959s) 🧠 Anti-aliasing raymarched surfaces: temporal reprojection, specular AA
- [23:06](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=1386s) 🛠️ Fixing the SortPoints flicker (buffer overrun + reset logic)
- [30:41](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=1841s) 💬 Car-paint materials: flakes plus clear coat (WorleyNoise)
- [32:29](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=1949s) 🆕 Customizable mesh drawing: a scriptable PBR draw operator
- [39:20](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=2360s) 📝 Modulating a surface with a distance field (CustomSDF)
- [41:17](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=2477s) 📝 Debugging via the generated shader-code output
- [44:42](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=2682s) 📝 Contour bands from an animated sphere field
- [49:52](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=2992s) 📝 Calling the built-in PBR from your snippet (SetMaterial, PointLight)
- [54:00](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=3240s) 💬 Point buffers: a scriptable DrawMeshAtPoints
- [58:44](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=3524s) 📝 Shared position inputs, gizmos and the Lights[] array
- [1:02:09](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=3729s) 📘 The custom-shader documentation and preset gallery
- [1:08:35](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=4115s) 📝 Text to points to instanced cubes, step by step
- [1:10:29](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=4229s) 🧠 Per-instance attributes: SelectPointsWithSDF + Points[pointIndex]
- [1:16:28](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=4588s) 📝 Color cycling via gradient remap; text resolution gotcha
- [1:19:57](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=4797s) 📘 PointsOnImage: density, threshold and performance
- [1:25:06](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=5106s) 🧠 Fixing lost vertex colors in CustomVertexShader
- [1:34:20](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=5660s) 📝 Endless animated stripes from a repeated plane field
- [1:45:57](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=6357s) 📝 Faking a Fresnel rim with SampleGradient
- [1:55:43](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=6943s) 📝 Extra textures via material slots; adding an image input live
- [2:05:45](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=7545s) 📝 Guarding optional inputs with UseFallbackTexture
- [2:07:50](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=7670s) 🎯 Cleaning up the fragment structure for a future shader graph
- [2:17:23](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=8243s) 🛠️ Double-click the background to exit to the project list
- [2:18:06](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=8286s) 🆕 Automatic backups and crash recovery
- [2:24:50](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=8690s) 📝 Git-ignoring meta, temp and render folders
- [2:39:29](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=9569s) 🎯 Roadmap: default depth sorting, raymarch step improvements
- [2:42:23](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=9743s) 🛠️ Timeline scrubbing, player resolution and bookmark ideas
- [2:48:03](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=10083s) 💬 Wireless connections: context variables vs. send/receive
- [2:52:31](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=10351s) 🆕 Annotations become nestable sections
- [2:55:15](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=10515s) 🎯 Reroute dots and reference-wire overlays
- [3:00:35](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=10835s) 🎯 Multi-selection parameter editing plans
- [3:05:35](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=11135s) 🎯 NuGet-based operator package distribution
- [3:16:40](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=11800s) 🎯 Character animation via glTF: CPU skinning first, then GPU
- [3:29:02](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=12542s) ⚠️ Bug: reusing one custom field twice in a combine
- [3:36:27](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=12987s) ⚠️ The default environment outshines custom lights (SetEnvironment)
- [3:44:20](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=13460s) 💬 Fixed shaders vs. uber-shaders; the material-system future
- [3:49:15](https://www.youtube.com/watch?v=fFpMpa7qTB4&t=13755s) 🎯 The envisioned node-based shader graph
