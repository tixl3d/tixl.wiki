# TiXL Meetup 2026-07-27 / Output Management, Projection Mapping & Custom Point Shaders
[← Prev](meetup.20260713) | [Next →](meetup.20260810)

A 3h31m TiXL developer meet-up previewing the 4.3 output-management and projection-mapping system (content, surfaces and outputs, photo-based calibration, shareable setups), with extended CustomPointShader live-coding for recoloring and selecting points, extending BlendPoints on stream, and a first drone-show prototype built with particle forces.

[![Introduction](https://img.youtube.com/vi/dvpmRmqHMj0/maxresdefault.jpg)](https://www.youtube.com/watch?v=dvpmRmqHMj0)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=dvpmRmqHMj0) 📝 Warm-up: a text scan-line particle emitter (Text, PointsOnImage)
- [8:11](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=491s) 💬 Why output management: too many output windows
- [10:27](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=627s) 📝 Recoloring point buffers with CustomPointShader
- [13:20](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=800s) 🧠 f, t and bias/gain: shaping per-point values
- [18:00](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=1080s) 📝 Live-coding a hue shift (RGB to HSV and back)
- [24:00](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=1440s) 🛠️ Saving shader snippets as presets
- [25:06](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=1506s) 🆕 Output management: design goals and scope
- [29:40](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=1780s) 🧠 Logical outputs vs. unstable display numbering
- [33:22](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=2002s) 📝 Demo: publish content, create outputs, bind displays
- [36:17](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=2177s) 📝 Slices, surfaces and homographic projection
- [49:20](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=2960s) 🧠 Projects, setups and machine bindings
- [53:02](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=3182s) 💬 Where Spout senders belong; update pitfalls
- [55:28](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=3328s) 📝 A virtual debug-overview setup
- [57:21](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=3441s) 🧠 Calibrating projectors from a reference photo
- [1:02:39](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=3759s) 🎯 Edge blending and wall-color compensation
- [1:09:02](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=4142s) 💬 Community feedback on the output UI
- [1:23:00](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=4980s) 🍿 A beat-reactive ceiling projection in ten minutes
- [1:26:52](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=5212s) 🧠 Why MapPointAttributes takes a gradient, not a texture
- [1:31:55](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=5515s) ⚠️ The FX-texture input only samples luminance
- [1:34:10](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=5650s) 📝 Sampling an image in a compute stage (SampleLevel)
- [1:40:18](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=6018s) 📝 Writing FX1 data for downstream operators
- [1:42:49](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=6169s) 📝 Selecting points by color similarity
- [1:51:15](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=6675s) 🆕 BlendPoints: the sliding-range mix
- [1:57:34](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=7054s) 📝 How to read a GPU operator's shader source
- [2:04:00](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=7440s) 📝 Live-extending BlendPoints with mapping modes
- [2:18:40](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=8320s) 💬 Design debate: blend modes and wrap-around pairing
- [2:33:30](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=9210s) 🎯 Attribute-driven transitions (F1 wipes)
- [2:39:55](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=9595s) ⚠️ Backwards compatibility locks published parameters
- [2:45:10](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=9910s) 💬 Drone-show constraints and export format (Sketch)
- [2:50:45](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=10245s) 📝 A 100-drone stand-in: mesh vertices to points
- [2:54:10](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=10450s) 📝 Speed-limited transitions via ReconstructiveForce
- [2:58:20](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=10700s) ⚠️ CollisionForce: sizes, cell size and misfires
- [3:05:00](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=11100s) 🎯 Baking and validating a show with PointTrailFast
- [3:14:17](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=11657s) 📘 VelocityForce: min/max speed clamps
- [3:16:39](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=11799s) 🧠 Inside CollisionForce: spatial hashing passes
- [3:26:33](https://www.youtube.com/watch?v=dvpmRmqHMj0&t=12393s) 📝 Debugging collision sizes with sphere instances
