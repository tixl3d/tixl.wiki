# TiXL Meetup 2026-08-24 / SDF Text Blending, Particle Lifetimes & Anaglyph Stereo
[← Prev](meetup.20260810) | [Next →](meetup.20260824)

A 4h35m TiXL developer meet-up: blending text-based SDFs and their pitfalls, the new player export with shader caching, a particle session on lifetimes and attribute mapping (including a live bug hunt), dissecting an anaglyph stereo rig with live C# work on CamPosition, creating RemapVec3 on the spot, and the physical-space output-management board.

[![Introduction](https://img.youtube.com/vi/CNvtNwG2Mls/maxresdefault.jpg)](https://www.youtube.com/watch?v=CNvtNwG2Mls)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=CNvtNwG2Mls) 📝 Warm-up: text as a height-map field (HeightMapSdf)
- [2:56](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=176s) 📝 Cropping and blending fields (CombineSDF, BlendSDFWithSDF)
- [5:17](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=317s) 🧠 Why blended SDFs shrink: ill-formed distance fields
- [7:30](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=450s) 📝 Looping a wipe with RepeatAxis
- [11:49](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=709s) 📝 Proper 2D text SDFs via JumpFloodFill + Image2dSDF
- [17:23](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=1043s) 📝 Fast image inversion and teal-orange grades (Tint)
- [22:05](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=1325s) ⚠️ Edge artifacts on texture-derived fields
- [27:20](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=1640s) ⚠️ JumpFloodFill lacks signed distances
- [30:00](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=1800s) 📝 Caching expensive branches with HasIntChanged
- [33:28](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=2008s) ⚠️ NoiseDisplaceSDF is expensive per raymarch step
- [36:58](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=2218s) 🆕 Player export: root wrapping, settings, stripping
- [41:00](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=2460s) 🆕 Shader caching: seconds instead of minutes
- [51:05](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=3065s) 🛠️ Alpha splash, soundtrack clips and player fixes
- [58:42](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=3522s) 🛠️ Auto-layout with G
- [1:14:40](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=4480s) 💬 Q&A: SDF text costs, VAT characters
- [1:27:21](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=5241s) 🧠 Particle lifetimes: TiXL vs. Unity's over-lifetime curves
- [1:29:24](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=5364s) 📝 Emitting along text outlines (LineTextPoints, ResampleLinePoints)
- [1:35:10](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=5710s) ⚠️ Default emit velocity and auto-derived lifetime
- [1:38:28](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=5908s) 📝 Over-lifetime fades via F1 + MapPointAttributes
- [1:41:17](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=6077s) 📝 Sphere bursts, orientation axes and RepeatAtPoints
- [1:48:39](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=6519s) 📝 Hot emissive colors, AGX tone mapping and glow
- [1:52:45](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=6765s) 📘 AudioReaction: threshold, level, accumulated
- [1:55:05](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=6905s) ⚠️ Hunting a lifetime wrap-around bug live
- [1:58:35](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=7115s) 🧠 NaN separator points and mapping over dead particles
- [2:09:55](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=7795s) 🍿 An anaglyph scene with mouse-tuned eye distance
- [2:12:30](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=7950s) 🧠 Stereo rigs: why ShiftCamera can't offset the eye
- [2:16:20](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=8180s) 📝 Rendering twice with Loop + context variables
- [2:20:30](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=8430s) 🧠 Eye separation vs. scene scale
- [2:28:22](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=8902s) 💬 Toward a proper stereo camera design
- [2:31:20](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=9080s) 📝 Packing the rig into a reusable symbol
- [2:36:30](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=9390s) 📝 Extending CamPosition with a camera reference (live C#)
- [2:40:48](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=9648s) ⚠️ Stale variables and force-invalidation
- [2:45:19](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=9919s) 🧠 How invalidation and caching actually work
- [2:59:12](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=10752s) 🛠️ Console-log click behavior fixed
- [3:03:08](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=10988s) 💬 Texture filtering: context settings vs. parameters
- [3:15:33](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=11733s) 📝 Creating RemapVec3 live by duplicating RemapVec2
- [3:22:20](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=12140s) ⚠️ Duplicated inputs need fresh GUIDs
- [3:28:00](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=12480s) 💬 Stylus support and a pen-input operator idea
- [3:38:22](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=13102s) 📝 Trigger-played video via StopWatch
- [3:54:53](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=14093s) 🎯 Output management: the physical-space board
- [4:13:20](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=15200s) 💬 Operators vs. board entities; sharable venue setups
- [4:22:38](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=15758s) 🧠 Composite outputs and resolution propagation
- [4:29:24](https://www.youtube.com/watch?v=CNvtNwG2Mls&t=16164s) 💬 Masks, domes and wrap-up
