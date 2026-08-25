# TiXL Meetup 2026-06-29 / Particles: Transparency, Sorting & FilterPoints
[← Prev](meetup.20260615) | [Next →](meetup.20260713)

A 4h06m TiXL 4.2-alpha developer meet-up with live Q&A, almost entirely hands-on particle work: why transparent particles get black outlines and how the z-buffer fights blending, sorting points back-to-front, the deep mechanics of FilterPoints and the particle buffer, building particle trails and branches, plus a long detour into snapshots/looks for live performance, I/O recording, video playback and a batch of operator-naming cleanups.

[![Introduction](https://img.youtube.com/vi/2X8LyBvB8H0/maxresdefault.jpg)](https://www.youtube.com/watch?v=2X8LyBvB8H0)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=2X8LyBvB8H0) 🆕 Dropped-frame intro + a forces/emit-velocity question (ParticleSystem, TurbulenceForce)
- [5:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=300s) 💬 Release plans and feature creep for 4.2
- [7:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=420s) 🆕 New help window with AI-summarized video references (deep-link index)
- [13:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=780s) 💬 Hover-to-show docs: useful or annoying?
- [18:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=1080s) ⚠️ Live render previews: bugs when editing values
- [22:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=1320s) 🛠️ Restyling the settings windows
- [28:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=1680s) 💬 Effective transparency on particles
- [30:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=1800s) 🧠 Z-buffer vs. blending: why particles get black outlines (DrawPoints)
- [36:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=2160s) 🧠 Order-independent transparency and the alpha cutoff
- [40:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=2400s) 📝 Generate-mipmaps for crisp, fast particle textures
- [41:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=2460s) 🍿 Sorting points back-to-front (SortPoints, cloud sprites)
- [50:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=3000s) 🎯 SortPoints as a DrawPoints option; rebuilding op graphs in C#
- [58:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=3480s) 📝 Particle trails by chaining particle systems (ParticleSystem, MaxParticleCount)
- [1:03:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=3780s) 📘 MapPointAttributes for fading trails
- [1:05:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=3900s) 📝 Staggered emission with FilterPoints + CountInt
- [1:11:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=4260s) 📝 Bypass vs. disconnect; click-to-insert auto-layout tips
- [1:20:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=4800s) 📘 CountInt: how it counts by itself every frame
- [1:23:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=4980s) 🧠 Inside the particle buffer: terminator points and wrap-around
- [1:29:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=5340s) 📝 Fixed-size buffers, emit-once and ReconstructForce
- [1:33:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=5580s) 🧠 FilterPoints deep dive: count, start index, step, scatter
- [1:46:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=6360s) 🍿 Audio-visual OSC live setup
- [1:49:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=6540s) 📝 Connecting an emitted point back to its trail (PairPointsForLines)
- [2:09:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=7740s) 📝 A simpler trail: emit the same point into a second small system
- [2:12:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=7920s) 🎯 Sorting by custom property (camera distance vs. plane, F1/F2)
- [2:15:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=8100s) 🛠️ FirstValidBuffer + removing the awkward camera reference (TransformConstBuffer)
- [2:26:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=8760s) ⚠️ Bug: reconnecting multiple wires at once scrambles inputs
- [2:44:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=9840s) 🛠️ Operator-name cleanup (AddInts, IntAdd, IntDiff)
- [2:49:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=10140s) 🛠️ Custom blend states + fixing operator output color (RenderTargetBlendDescription)
- [2:56:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=10560s) 🧠 SDF ray-marching internals and overshoot tricks
- [3:00:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=10800s) 🎯 Outputting color/material from a custom SDF
- [3:11:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=11460s) 💬 New user from Touch Designer / Blender; live workflow
- [3:14:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=11640s) 🆕 Snapshots & looks: a live-performance pitch
- [3:21:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=12060s) 💬 Macro controls, summaries and blending scenes
- [3:32:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=12720s) 🆕 Media clips and I/O recording; importing MIDI files
- [3:44:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=13440s) 💬 Feature request: soft shadows (DrawMeshWithShadow)
- [3:49:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=13740s) ⚠️ Read-only operator dialog bug; running on Linux
- [3:53:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=13980s) 🆕 Nightly builds and the safe parallel-install workflow
- [3:56:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=14160s) 🆕 Video playback: proxy videos, fast-seeking vs. GPU decode
- [4:05:00](https://www.youtube.com/watch?v=2X8LyBvB8H0&t=14700s) 💬 Wrap-up + a SortPoints fix from the chat
