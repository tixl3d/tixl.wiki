# TiXL Meetup 2026-06-15 / Per-Parameter Snapshots, FFmpeg Clips, MIDI Recording & DMX Lighting
[← Prev](meetup.20260601) | [Next →](meetup.20260629)

A 4h45m TiXL 4.2-alpha developer meet-up with live Q&A: a reworked per-parameter snapshot/preset control, the FFmpeg-based video / audio / data clip system with MIDI & OSC recording and playback, an equirectangular 360° dome workflow, guided feature tests, and a hands-on look at driving Art-Net / DMX stage lights from points.

[![Introduction](https://img.youtube.com/vi/Kg5UcJJWt80/maxresdefault.jpg)](https://www.youtube.com/watch?v=Kg5UcJJWt80)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=Kg5UcJJWt80) 📝 Improvised intro graph (LineTextPoints, lines, noise)
- [4:33](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=273s) 🆕 Per-parameter snapshots: expose single parameters
- [8:11](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=491s) 🧠 Overshooting, reverting, and stepping/blending presets
- [14:50](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=890s) 📘 ChromaticDistortion as a snapshot-indexed post effect
- [16:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=960s) 🆕 The snapshot control view as a scene overview
- [22:13](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=1333s) ⚠️ Grouping into a new symbol breaks the snapshot mapping
- [31:40](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=1900s) 💬 A 2D preset landscape via t-SNE dimensionality reduction
- [39:46](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=2386s) 🧠 Why per-parameter capture stays flat by default
- [43:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=2580s) 🎯 Preset groups, auto-transitions and VJ automation
- [50:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=3000s) 🍿 Building a VJ scene with calm/shake snapshots
- [1:02:50](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=3770s) 🧠 Snapshot vs. preset: who owns the saved values
- [1:06:30](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=3990s) ⚠️ Gradients blend only with matching step counts
- [1:14:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=4440s) 🎯 Number-key bookmarks for snapshots, graphs and pins
- [1:18:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=4680s) ⚠️ 4.2 snapshot backward-compatibility notes
- [1:32:50](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=5570s) 🆕 Guided feature tests and the SkillQuest tour
- [1:33:50](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=5630s) 🛠️ Markdown help links and versioned alpha folders
- [1:51:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=6660s) 🧠 Moving video playback from Media Foundation to FFmpeg
- [1:55:50](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=6950s) 🆕 VideoClip: pooled players, auto-collect and crossfade
- [2:03:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=7380s) 🧠 Fast-seek cache vs. GPU playback-performance mode
- [2:08:30](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=7710s) 💬 Why slow seeking is the encoding (GOP size) + FFmpeg rant
- [2:22:40](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=8560s) 📘 PlayVideo on FFmpeg with override-time-in-seconds
- [2:23:40](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=8620s) 📝 Dropping an MP3 to make an audio clip with spectrum
- [2:27:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=8820s) 🆕 Recording and replaying MIDI / OSC into data clips
- [2:34:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=9240s) 📝 MIDI key ranges and the AnalyzePianoMidi operator
- [2:48:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=10080s) 🛠️ Exporting and cleaning recorded data channels as CSV
- [2:54:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=10440s) ⚠️ Per-project meta folder for snapshots, thumbnails, backups
- [3:06:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=11160s) 🍿 Driving a 360° projection dome via equirectangular Spout/NDI
- [3:08:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=11280s) 🧠 SliceViewport: skip shading unused regions
- [3:10:13](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=11413s) 🧠 Raymarching the visible band by changing the projection
- [3:18:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=11880s) 🛠️ Disabling a face camera and feeding a black texture
- [3:23:20](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=12200s) 💬 What a Shader Resource View actually is
- [3:25:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=12300s) ⚠️ Fixing billboard distortion with point orientation
- [3:29:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=12540s) 📘 DrawRayLines for lines that cross the camera plane
- [3:34:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=12840s) 💬 Supporting the project (server boosts)
- [3:37:40](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=13060s) 🆕 Control+Shift+D: duplicate with connections
- [3:40:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=13200s) 🧠 Dev workflow: git worktrees and a second TiXL instance
- [3:55:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=14100s) 📝 Authoring SkillQuest levels live
- [4:09:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=14940s) 🍿 The motorized microscope rig (ESP32) and stage lighting
- [4:14:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=15240s) 🧠 How Art-Net and DMX actually work
- [4:23:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=15780s) 📘 PointsToDmxLights: each point becomes a fixture
- [4:30:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=16200s) 💬 Aiming moving heads and surprisingly cheap fixtures
- [4:36:00](https://www.youtube.com/watch?v=Kg5UcJJWt80&t=16560s) 💬 Wrap-up and next steps
