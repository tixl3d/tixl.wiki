# TiXL Meetup 2026-10-19 / Vulkan on Mac, MIDI Aliases, Docs & SkillQuest Authoring
[← Prev](meetup.20261005) | [Next →](meetup.20261102)

A 2h22m TiXL developer meet-up: the cross-platform 4.4 preview now runs on Vulkan and SDL — shown live on a MacBook Air — plus MIDI device aliases, throttled and frame-rate-independent particle emission, and a look at frame timing, slang and the visual tests. Then a long talk on documentation and how to contribute, and a walkthrough of authoring SkillQuest levels: tour points, snapshot-guarded solutions, and sharing projects as packages.

[![Introduction](https://img.youtube.com/vi/fMkOIUdJNaQ/maxresdefault.jpg)](https://www.youtube.com/watch?v=fMkOIUdJNaQ)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=fMkOIUdJNaQ) 💬 Welcome: the 4.4 Linux-port branch next to 4.3
- [3:57](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=237s) 🆕 Vulkan instead of DirectX, SDL instead of WinForms
- [4:55](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=295s) 📝 Text-outline particles (DetectEdges, PointsOnImage)
- [8:21](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=501s) 🧠 One MIDI wrapper with a backend per OS
- [10:33](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=633s) 🆕 MIDI device aliases across machines and controllers
- [17:40](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=1060s) 🛠️ Auto layout with G, trackpads and odd DPIs
- [19:17](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=1157s) 📝 Throttling emission (AnimBoolean, ModInt, FilterPoints)
- [23:39](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=1419s) 💬 Frame-rate-independent emits (LastFrameDuration)
- [28:18](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=1698s) 🆕 Builds per tag: Flatpak, tarball, signed DMG
- [31:19](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=1879s) 🍿 Installing and running TiXL on a MacBook Air
- [32:47](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=1967s) ⚠️ UI scale on macOS, and a mouse-offset bug
- [40:13](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=2413s) ⚠️ Video playback needs FFmpeg on Mac and Linux
- [42:52](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=2572s) 💬 Delta time in WebGL vs. TiXL's Time
- [47:06](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=2826s) 🧠 Why frame timing on Windows is a nightmare
- [51:48](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=3108s) 🧠 No GLSL: a DirectX-shaped facade over Vulkan
- [55:06](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=3306s) 🧠 HLSL through slang to SPIR-V
- [56:27](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=3387s) 📝 Visual reference tests on Vulkan, and MoltenVK on Mac
- [1:05:16](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=3916s) 🆕 The help panel shows meetup excerpts per operator
- [1:07:13](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=4033s) 💬 Docs: videos, the wiki and discoverability
- [1:12:20](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=4340s) 💬 What AI should write in the docs, and what humans do
- [1:32:11](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=5531s) 💬 Contributing docs and renames via pull requests
- [1:36:50](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=5810s) ⚠️ Renames are safe; removed params and new defaults aren't
- [1:42:18](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=6138s) 📝 Editing SkillQuest from a source checkout
- [1:44:05](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=6245s) 🧠 Anatomy of a SkillQuest level
- [1:49:03](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=6543s) 📝 A first puzzle (FloatToInt, PickString, Time)
- [1:54:31](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=6871s) 🛠️ A snapshot marks the solution, warns on stray edits
- [1:57:33](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=7053s) 📝 The tour-point editor and markdown round-trip
- [2:02:06](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=7326s) 🎯 Tour points for your own projects and how-tos
- [2:06:37](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=7597s) 🆕 Sharing a project as a package
- [2:11:49](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=7909s) 🎯 Locked levels, and linking levels from the docs
- [2:16:20](https://www.youtube.com/watch?v=fMkOIUdJNaQ&t=8180s) 💬 LPM Rome, and wrap-up
