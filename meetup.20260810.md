# TiXL Meetup 2026-08-10 / Drone-Show Choreography, Video Pipeline & Audio Graph
[← Prev](meetup.20260727) | [Next →](meetup.20260824)

A 5h33m TiXL developer meet-up: reaction-diffusion feedback experiments, a broad 4.3 preview (asset link files, the node-based audio graph, timeline video editing, FFmpeg playback, HAP export, texture-array frame history), and a long collaborative session choreographing a 100-drone show with speed and collision validation and a texture export to Blender.

[![Introduction](https://img.youtube.com/vi/F8J8w-JK3hA/maxresdefault.jpg)](https://www.youtube.com/watch?v=F8J8w-JK3hA)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=F8J8w-JK3hA) 📝 Warm-up: physarum + reaction-diffusion feedback (Sharpen, Blur)
- [11:15](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=675s) 📝 FastBlur and 32-bit textures in feedback loops
- [14:06](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=846s) 📝 Masked parameter sweeps; steering with DirectionalBlur
- [21:23](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=1283s) 📝 Warping the diffusion with ShardNoise
- [25:36](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=1536s) 🎯 Output management: the physical-units canvas
- [32:10](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=1930s) 🆕 The timeline as a lightweight video editor
- [34:20](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=2060s) 🆕 Asset link files: per-machine media paths
- [39:07](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=2347s) 🆕 The node-based audio graph (PlayAudioClip, envelopes)
- [48:39](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=2919s) 🧠 Nested clips with local time ("pre-comps")
- [55:54](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=3354s) 📘 PlayVideo vs. VideoClip: random access vs. frame-sync
- [59:06](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=3546s) 🧠 GPU decode: the playback-performance mode
- [1:03:05](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=3785s) 📝 A clip switcher from FilesInFolder
- [1:05:40](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=3940s) 🧠 Why seeking is slow (GOP length); HAP and ProRes
- [1:08:24](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=4104s) 🆕 Continuous render range for capturing improvisation
- [1:09:30](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=4170s) ⚠️ HAP export needs a .mov container
- [1:20:29](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=4829s) 📝 Frame history with KeepInTextureArray
- [1:23:55](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=5035s) 📝 Time displacement from a Texture2DArray (CustomPixelShader)
- [1:30:15](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=5415s) ⚠️ Texture formats silently promoted to 16-bit
- [1:37:43](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=5863s) 📘 TimeDisplace: the ready-made version
- [1:39:30](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=5970s) 📝 Pre-warming the history buffer (Once, CountInt, StopWatch)
- [1:46:31](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=6391s) 📝 Crude motion detection from frame differences
- [1:59:48](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=7188s) 📝 Where the background soundtrack lives now
- [2:04:12](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=7452s) 📝 Building the drone-show scene: night sky and flight cage
- [2:20:08](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=8408s) 💬 Emulating a 10 FPS device; a project frame-rate idea
- [2:23:00](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=8580s) 📝 A logo as 100 drone positions (DetectEdges, PointsOnImage)
- [2:32:33](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=9153s) 🧠 Speed validation in a CustomPointShader (previous-frame trick)
- [2:47:00](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=10020s) 📝 Brute-force separation checks and visible safety spheres
- [2:57:40](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=10660s) 💬 SVG outlines as evenly spaced targets
- [3:02:51](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=10971s) 📝 Speed-limited morphs via particles + ReconstructiveForce
- [3:06:30](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=11190s) 📝 Tuning CollisionForce for a real safety radius
- [3:19:56](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=11996s) 🧠 Reconstruction vs. collision: the tuning fight
- [3:27:10](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=12430s) 📝 Chaining crossfades to a spiral formation
- [3:33:09](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=12789s) 🧠 Inside CollisionForce: hashing and resolve speed
- [3:40:15](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=13215s) 📝 Baking the show to a texture for Blender
- [4:12:40](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=15160s) 🧠 Bloom under RenderDoc: a frame-capture tour
- [4:49:00](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=17340s) 📝 Fleet-wide color fades and choreography polish
- [5:29:37](https://www.youtube.com/watch?v=F8J8w-JK3hA&t=19777s) ⚠️ Strip QA warning colors before exporting
