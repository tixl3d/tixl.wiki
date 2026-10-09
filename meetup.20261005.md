# TiXL Meetup 2026-10-05 / The Linux & Vulkan Port, Time & Beat Sync, Projector Calibration
[← Prev](meetup.20260921) | [Next →](meetup.20261019)

A 4h23m TiXL developer meet-up: the first long look at the Linux port — SDL instead of WinForms, a thin facade carrying the old SharpDX calls to Vulkan 1.3, existing HLSL compiled through slang to SPIR-V, and 90 of 100 visual reference tests passing natively on Arch — then a community half on how bars and external clocks drive time, render-target economics, a photo-based projector calibration, and screen-space derivatives for anti-aliased field edges.

[![Introduction](https://img.youtube.com/vi/InYRdFAZBm8/maxresdefault.jpg)](https://www.youtube.com/watch?v=InYRdFAZBm8)

🆕 new feature · 🛠️ improvement · 📘 operator · 📝 walkthrough · 🧠 deep dive · 🍿 showcase · 🎯 planned · 💬 discussion · ⚠️ heads-up

Chapters
- [0:00](https://www.youtube.com/watch?v=InYRdFAZBm8) 💬 Welcome: the release calendar and what v4.3 needs
- [4:05](https://www.youtube.com/watch?v=InYRdFAZBm8&t=245s) 🎯 Why the free time goes into the Linux port
- [9:06](https://www.youtube.com/watch?v=InYRdFAZBm8&t=546s) ⚠️ AbletonLinkSync only reaches the branch it feeds
- [14:33](https://www.youtube.com/watch?v=InYRdFAZBm8&t=873s) 📝 A title card (Text, FastBlur, LinearGradient, Steps)
- [17:48](https://www.youtube.com/watch?v=InYRdFAZBm8&t=1068s) 📝 Output setup: a central output onto a display
- [22:12](https://www.youtube.com/watch?v=InYRdFAZBm8&t=1332s) 📝 Two patches splitting one monitor
- [25:30](https://www.youtube.com/watch?v=InYRdFAZBm8&t=1530s) 🎯 Panels in own windows, and a hot-standby machine
- [33:12](https://www.youtube.com/watch?v=InYRdFAZBm8&t=1992s) 🧠 Whiteboard: WinForms, SharpDX, ImGui and Bass
- [37:25](https://www.youtube.com/watch?v=InYRdFAZBm8&t=2245s) 🆕 SDL replaces WinForms; a facade onto Vulkan 1.3
- [40:07](https://www.youtube.com/watch?v=InYRdFAZBm8&t=2407s) 📝 The player first: 90 of 100 visual tests pass
- [44:37](https://www.youtube.com/watch?v=InYRdFAZBm8&t=2677s) 🆕 HLSL survives: slang compiles it to SPIR-V
- [46:55](https://www.youtube.com/watch?v=InYRdFAZBm8&t=2815s) 🎯 No TiXL 5 break, and what slang's strictness costs
- [52:06](https://www.youtube.com/watch?v=InYRdFAZBm8&t=3126s) 🆕 The linux-port branch, tag 4.4 and build actions
- [57:33](https://www.youtube.com/watch?v=InYRdFAZBm8&t=3453s) 🍿 Live on Arch: dotnet build, 2s startup, tests
- [1:05:58](https://www.youtube.com/watch?v=InYRdFAZBm8&t=3958s) ⚠️ NDI's license blocks packages; audio via PipeWire
- [1:09:56](https://www.youtube.com/watch?v=InYRdFAZBm8&t=4196s) 🍿 The ImGui UI, image export and drag-and-drop work
- [1:12:12](https://www.youtube.com/watch?v=InYRdFAZBm8&t=4332s) 💬 How to help: crashes, shader errors, feature tests
- [1:16:40](https://www.youtube.com/watch?v=InYRdFAZBm8&t=4600s) ⚠️ Wayland only, and SVG moving to Skia everywhere
- [1:22:45](https://www.youtube.com/watch?v=InYRdFAZBm8&t=4965s) 💬 Why Linux: Windows fatigue, plus Pi and ARM
- [1:35:21](https://www.youtube.com/watch?v=InYRdFAZBm8&t=5721s) 🧠 Time is bars, not seconds — and external clocks
- [1:38:24](https://www.youtube.com/watch?v=InYRdFAZBm8&t=5904s) 📝 A clock from RadialPoints, with AnimValue kicks
- [1:42:42](https://www.youtube.com/watch?v=InYRdFAZBm8&t=6162s) 📘 Seconds not bars: SetTime and SetPlaybackTime
- [1:54:47](https://www.youtube.com/watch?v=InYRdFAZBm8&t=6887s) 🧠 No route node: portals and pull-based evaluation
- [2:01:33](https://www.youtube.com/watch?v=InYRdFAZBm8&t=7293s) 💬 One voice per note, and C# delegates as the answer
- [2:10:25](https://www.youtube.com/watch?v=InYRdFAZBm8&t=7825s) 🎯 PBR roadmap: reflections, cube maps, variations
- [2:13:49](https://www.youtube.com/watch?v=InYRdFAZBm8&t=8029s) 🧠 Why the renderer stays forward: MSAA, über-shaders
- [2:19:00](https://www.youtube.com/watch?v=InYRdFAZBm8&t=8340s) 🍿 A vibe-coded reroute point, Houdini-style
- [2:30:21](https://www.youtube.com/watch?v=InYRdFAZBm8&t=9021s) ⚠️ A deleted central output leaves a ghost
- [2:42:39](https://www.youtube.com/watch?v=InYRdFAZBm8&t=9759s) 🧠 Focus-loss frame drops, and the performance graph
- [2:55:30](https://www.youtube.com/watch?v=InYRdFAZBm8&t=10530s) 🛠️ Untick update on unused outputs; keystoning
- [3:02:22](https://www.youtube.com/watch?v=InYRdFAZBm8&t=10942s) 📝 Tracing a reference photo and straightening it
- [3:08:13](https://www.youtube.com/watch?v=InYRdFAZBm8&t=11293s) 🍿 Calibrating by dragging markers onto the wall
- [3:17:00](https://www.youtube.com/watch?v=InYRdFAZBm8&t=11820s) 🛠️ Render targets by the pixel; tone mapping late
- [3:24:03](https://www.youtube.com/watch?v=InYRdFAZBm8&t=12243s) 📝 The texture-info overlay and render-target wins
- [3:29:22](https://www.youtube.com/watch?v=InYRdFAZBm8&t=12562s) ⚠️ A 0×0 source stretches DrawBillboards
- [3:38:22](https://www.youtube.com/watch?v=InYRdFAZBm8&t=13102s) 📘 Layer2d snapping, RemapColor, publishing an input
- [3:46:56](https://www.youtube.com/watch?v=InYRdFAZBm8&t=13616s) 🛠️ "Paste values", and Ctrl+F as a history list
- [3:53:13](https://www.youtube.com/watch?v=InYRdFAZBm8&t=13993s) 📝 CustomDrawMesh: flat and lit mixed by a dot product
- [4:05:24](https://www.youtube.com/watch?v=InYRdFAZBm8&t=14724s) 📝 A gradient from field distance, and alpha cutoff
- [4:09:34](https://www.youtube.com/watch?v=InYRdFAZBm8&t=14974s) 🧠 Screen-space derivatives: ddx, ddy and fwidth
- [4:14:00](https://www.youtube.com/watch?v=InYRdFAZBm8&t=15240s) 🍿 fwidth as a smooth-step width — free anti-aliasing
- [4:22:23](https://www.youtube.com/watch?v=InYRdFAZBm8&t=15743s) 💬 Wrap-up: test Linux, test the output system
