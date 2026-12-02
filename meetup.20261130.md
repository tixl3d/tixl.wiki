# TiXL Meetup 2026-11-30 / Geometry Ops, Lights & Reflections, Extensions
[← Prev](meetup.20261116) | [Next →](meetup.20261214)

A 3h34m TiXL developer meet-up: the reworked CPU geometry operators — domains, attributes, 2D curve booleans, extrusion, Voronoi fracture and mesh chunks — then a render stack where lights, shadows and screen-space reflections come from the context, how raymarched fields carry materials and UVs, a Q&A on masks, feedback and cheap scene switching, and the new extension system with community demos.

[![Introduction](https://img.youtube.com/vi/uYM4_JwIMfc/maxresdefault.jpg)](https://www.youtube.com/watch?v=uYM4_JwIMfc)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=uYM4_JwIMfc) 💬 Welcome: missing notes, v4.4 almost released
- [4:12](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=252s) 🆕 Reworked geometry ops: preview and domain toolbar
- [7:39](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=459s) 📝 Text to solid: OffsetCurves, MergeCurves, extrude
- [9:06](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=546s) 📝 VoronoiFracture with ScatterPointsInVolume
- [10:09](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=609s) 🛠️ Mesh chunks: one draw call, points included
- [12:33](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=753s) 📝 Scattering fragments (SelectPointsWithSDF)
- [14:17](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=857s) 🧠 Why geometry runs on the CPU: n-gons, splines
- [15:10](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=910s) 📝 An arrow from NGonCurves and a 2D boolean
- [18:47](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=1127s) 🧠 Attributes, domains and CustomGeometryAttribute
- [25:00](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=1500s) 🆕 Smart titles show parameter values on nodes
- [27:06](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=1626s) ⚠️ Attributes lost in merges; planar-only extrusion
- [34:21](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=2061s) 🆕 Labels, ranges and clamping for custom op inputs
- [37:31](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=2251s) 🍿 The fracture example with a ParticleSystem
- [42:50](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=2570s) 🆕 RenderTarget bundles all buffers (RenderScene)
- [45:00](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=2700s) 🧠 Screen-space lighting via the evaluation context
- [46:16](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=2776s) 🆕 Per-object reflections with SetMaterial
- [47:29](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=2849s) 🆕 SpotLight and SetShadow: shadows without wiring
- [50:43](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=3043s) ⚠️ Buffer bandwidth; no per-mesh shadow opt-out yet
- [56:17](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=3377s) 🛠️ Integer inputs as dropdowns and switches
- [57:14](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=3434s) 📝 Field materials and reflections (SetSDFMaterial)
- [1:01:31](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=3691s) 📝 A reflective checkerboard floor (CheckerBoard)
- [1:07:27](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=4047s) 🧠 CustomSDF ranges, and why it returns only distance
- [1:13:25](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=4405s) 🧠 How raymarched fields get materials and UVs
- [1:25:39](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=5139s) 📝 A master mask (Blend, Layer2d, RemapColor)
- [1:32:22](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=5542s) 📝 Feedback on video (PlayVideo, AdvancedFeedback)
- [1:37:07](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=5827s) 🛠️ Live shader edit: alpha weights for DetectEdges
- [1:45:29](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=6329s) 📝 First VJ set: project, settings, output setup
- [1:53:51](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=6831s) 🧠 The built-in benchmark and performance tips
- [1:59:33](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=7173s) 📘 Cheap scene switching (Switch, BlendScenes)
- [2:03:42](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=7422s) 🆕 CustomPixelShader errors; merging image effects
- [2:09:07](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=7747s) 🆕 Alt-drag to bend and split connections
- [2:13:05](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=7985s) 📘 TrackMarkers: GPU point tracking (experimental)
- [2:19:27](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=8367s) 🆕 Extensions: smaller installer, optional NDI
- [2:24:37](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=8677s) 🍿 Community: physics, OpenVDB, depth AI, lasers
- [2:42:16](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=9736s) 📝 A plane and grid from curves (FillCurves, slices)
- [2:48:51](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=10131s) 📝 MergeVertices driven by a selection falloff
- [2:52:45](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=10365s) 💬 Attribute propagation: what still needs fixing
- [3:01:49](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=10909s) 🍿 Collaboration, synced machines and failover
- [3:08:39](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=11319s) 🧠 Hosting an extension: registry and packages
- [3:16:41](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=11801s) 💬 Library vs. extensions, and licenses
- [3:28:07](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=12487s) ⚠️ Mac support needs real Apple hardware
- [3:31:54](https://www.youtube.com/watch?v=uYM4_JwIMfc&t=12714s) 💬 Wrap-up: test geometry ops and new lights
