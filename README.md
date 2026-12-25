
<img width="2730" height="1536" alt="n1" src="https://github.com/user-attachments/assets/521645a8-6a02-459c-861b-03c596047262" />


# 🧙 Ni no Kuni VR (NNKVR)

Play **Ni no Kuni: Wrath of the White Witch Remastered** in full stereo 3D, in any OpenXR headset.

> 🎮 Any store &nbsp;•&nbsp; 🥽 Any headset &nbsp;•&nbsp; 🕹️ Gamepad or keyboard and mouse &nbsp;•&nbsp; 🚧 Alpha


<img width="4968" height="2670" alt="NNKVR_20261224_230311_730_left" src="https://github.com/user-attachments/assets/bc4eb90e-0277-4160-8f58-e2110ee32e07" />


---

## 📥 Install

| Step | Do this |
|:---:|---|
| **1** | Open the **`mod`** folder and copy **`dxgi.dll`** and **`nnkvr_config.txt`** |
| **2** | Paste them next to the game's exe (`NinoKuni_WotWW_Remastered.exe`) |
| **3** | Start your VR software and connect the headset |
| **4** | Start the game as usual, then press **`Insert`** for the VR panel |

🔄 **Update:** replace `dxgi.dll` only. Your settings are kept.

🗑️ **Uninstall:** delete `dxgi.dll`, `nnkvr_config.txt` and the `NNKVR` folder.

---

## ⚠️ Before you play

| | |
|---|---|
| 🚫 **Remove** | Other camera or head-tracking mods for this game, and NiNoKuniFix |
| 📴 **Turn off** | Motion smoothing (ASW, SSW, SteamVR) and frame generation (Lossless Scaling and others) |
| 🔁 **Already using a `dxgi.dll`?** | Use **`alternative\version.dll`** instead. Never use both |
| 🟢 **Game Pass / Microsoft Store** | The game's exe is in its `Content` folder |

---

## ✨ Features

| | Feature | What you get |
|:---:|---|---|
| 👀 | **Native stereo** (default) | The game draws both eyes in the same moment |
| ⚡ | **Alternate eye (AER)** | Lighter on the GPU: one eye per frame |
| 🥽 | **Fits your headset** | Its real resolution, shape and field of view, set up by itself |
| 🧭 | **6DOF head tracking** | Look and lean freely, with a level horizon |
| 🧍 | **First person** | See the world from the character's head: field, towns and combat |
| 🏘️ | **Town camera** | Third person behind the character in towns, turned with the right stick or mouse |
| 🎯 | **Head aim** | Walk where you look |
| 💬 | **HUD and subtitles in 3D** | Set their size and distance |
| 🖥️ | **Flat screen** | Videos, title and pause menus on a virtual screen |
| 🌫️ | **Depth of field off** | A sharp picture wherever you look |
| ⏱️ | **FPS limiter** | Steady at your headset's own rate, or at 60 fps |
| 🔍 | **Upscaler** | More speed: lower `VR resolution`, the mod upscales it |
| ⏩ | **Intro skip** | Straight to the title screen |
| 📖 | **VR panel** | Every setting in the headset, changed live |

---

## 🎮 Controls

| Key | Action |
|:---:|---|
| **`Insert`** or hold **`L3 + R3`** | 📖 VR panel |
| **`F9`** | 🧭 Recenter |
| **`End`** | 🧍 First person on / off |
| **`Home`** | 🏘️ Town camera: third person / the game's own |
| **`F8`** | 👀 Change 3D mode |
| **`F7`** | 💬 HUD on / off |
| **`F6`** | 🖥️ Flat screen on / off |
| **`Delete`** | 📸 Screenshot |

Change any of them on the panel's **Hotkeys** tab.

---

## 🛠️ Quick fixes

| Problem | Try this |
|---|---|
| 🖤 No picture in the headset | Start the VR software first and make it the active OpenXR runtime |
| ❌ Nothing happens at all | No `NNKVR` folder next to the exe? Use `version.dll` instead of `dxgi.dll` |
| 🐢 Low frame rate | Lower `VR resolution`, set `FPS limiter` to 60, or use Alternate eye |
| 🌍 World too big or small | Change `World scale` (1.50 by default) |
| 💬 Subtitles too near or far | Change `HUD / subtitle depth` |
| 🧍 First-person eye not right | Change `First person: eye Y` (height) and `eye Z` (forward) |
| 🏘️ A town looks unfinished from some angles | It was built for a fixed view. Press `Home` for the game's own camera |
| 👓 3D looks inside out | Turn on `Swap eyes` on the Advanced tab |
| 💥 Crashed three times at start | The next start runs without VR, the one after it tries again. Send the logs |
| 🔎 Changed `VR resolution` | Restart the game to use it |
| ♻️ Start over | Delete `nnkvr_config.txt` |

---

## 🐞 Report an issue

| Step | Do this |
|:---:|---|
| **1** | When it happens, press **Mark an issue in the log** (panel, View tab) |
| **2** | Press **Make a report folder** on the same tab |
| **3** | Zip the new `NNKVR\report_...` folder and send it |
| **4** | Add your headset, GPU, VR software, 3D mode and what you saw |

If the panel does not open, send `NNKVR\nnkvr.log` and `NNKVR\xrhost.log`.

---

## 💛 Credits

| | Who | For |
|:---:|---|---|
| 🧩 | **mark-mon** | GOTGVR, the VR framework this mod is built on |
| 📷 | **ghostinthecamera**, **Hattiwatti** | Ni no Kuni Remastered camera tools |
| 📷 | **Otis_Inf** | IGCS camera system |
| 🖼️ | **Lyall** | NiNoKuniFix: screen layout research |
| 🧭 | **Ni no Kuni head-tracking mod** | Camera notes |
| 📘 | **Stereo and Resize Fixes** guide | Native stereo and resize rules |
| 🪝 | **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| 🪟 | **Omar Cornut** | Dear ImGui (MIT) |
| 🥽 | **Khronos Group** | OpenXR SDK (Apache 2.0) |

---

<sub>🔧 Modders: see `EXE_REPORT.md`, `NOTES.md` and `source\`. &nbsp;•&nbsp; Ni no Kuni is a trademark of LEVEL-5 / Bandai Namco Entertainment. Unofficial fan mod, no game files included.</sub>
