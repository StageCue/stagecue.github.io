<p align="center">
  <img src="assets/banner.svg" alt="StageCue: show control and video playback in your browser" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0-f5a000?style=flat-square" alt="Version 1.0">
  <img src="https://img.shields.io/badge/single%20file-HTML-2ecc40?style=flat-square" alt="Single HTML file">
  <img src="https://img.shields.io/badge/build%20step-none-555?style=flat-square" alt="No build step">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square" alt="Apache 2.0 license"></a>
</p>

<p align="center">
  <b>Drag in video, images and audio. Build a cue list. Run the show.</b><br>
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-the-interface">Interface</a> ·
  <a href="#️-keyboard-shortcuts">Shortcuts</a> ·
  <a href="#-browser-notes">Browser notes</a>
</p>

<p align="center">
  <img src="assets/playback.svg" alt="Cues advancing from the playlist to the program output" width="100%">
  <br><sub>Animated illustration, not a screenshot</sub>
</p>

## 🚀 Quick start

No install and no build step. Everything is in `index.html`; only the optional AI assist downloads extra files.

To host it on GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select your main branch and `/ (root)`.

```bash
git clone <your-repo-url>
cd <your-repo-folder>
python3 -m http.server 8000
```

Open <http://localhost:8000>. You can also double-click the file, but some browser features may be limited that way.

1. Create a project and pick 1 to 4 output screens.
2. Drop media or a `.pptx` onto the playlist, or click **Add demo cues**.
3. Open **Output → Output windows…**, drag the window to your second display and double-click it for fullscreen.
4. Press **GO** (<kbd>G</kbd>). <kbd>Space</kbd> plays and pauses.

Before a show, run **File → Check show** to confirm every cue loads.

## ✨ Features

| | |
|---|---|
| 🎬 **Cue list** | Video, audio and stills, drag to reorder, search, filter, colour tags, duplicate, undo/redo |
| 📑 **PowerPoint import** | Each visible slide becomes a still cue, with speaker notes |
| ⏱️ **Timing** | SMPTE timecode (24, 25, 29.97 non-drop, 30), in/out points, loops, auto-next, delays, clock-timed cues |
| 🎚️ **Transitions** | Crossfades, fade in/out, main fader, panic |
| 🎨 **Inspector** | Position, scale, rotation, flip, fit, brightness, contrast, saturation, hue, grayscale, blur |
| 🖥️ **Outputs** | Multiple output windows, per-screen resolution, video wall, corner correction |
| 🧩 **Layers and titles** | Picture-in-picture layers, group cues, name titles |
| 🛑 **Operator tools** | GO, black, freeze, test pattern, solid colour, countdown, show lock, emergency stop |
| 📡 **Broadcast** | Peer-to-peer WebRTC to another browser |
| 📱 **Remote and backup** | Run GO, Stop and Black from a second device, or have a backup machine follow |
| 🎛️ **Controllers** | Stream Deck over WebHID, MIDI pads and faders |
| 🧰 **Pro tools** | Stage display, audio output choice, volume matching, show log |
| 🤖 **AI assist** | Edit cues by typing and name cues from their pictures, on your own computer |
| 💾 **Projects** | Autosave, JSON save/open, show packages with media, media relink, CSV cue sheet |

PowerPoint import is simplified. It draws text, pictures, basic shapes and plain tables, but not charts, SmartArt, animations or embedded media. Compare the cues with your original deck.

## 🧭 The interface

| Where | What is there |
|---|---|
| **File** | New, open, save, relink media, check show, export cue sheet |
| **Cues** | Add media, duplicate, undo, redo |
| **Output** | Output windows, video wall, fullscreen preview, broadcast, Stream Deck |
| **Tools** | Layers, timing and remote, pro tools, AI assist |
| **View** | Preferences, name overlay, keyboard shortcuts |
| **Live** | Stop, black, freeze, test pattern, colour, lock |
| **Left panel** | Timecode, transport, GO, panic and the playlist |
| **Right panel** | Cue inspector, in collapsible sections |
| **Bottom bar** | Main fader, and buttons to hide the playlist or inspector |

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| <kbd>G</kbd> | GO: start the waiting cue, or play the next one |
| <kbd>Space</kbd> | Play / pause |
| <kbd>B</kbd> or <kbd>.</kbd> | Black |
| <kbd>S</kbd> | Stop |
| <kbd>N</kbd> / <kbd>P</kbd> | Next / previous cue |
| <kbd>Page Down</kbd> / <kbd>Page Up</kbd> | Next / previous cue (presentation clickers) |
| <kbd>Ctrl/⌘</kbd> + <kbd>↓</kbd> / <kbd>↑</kbd> | Next / previous cue |
| <kbd>L</kbd> | Loop current cue |
| <kbd>F</kbd> | Fullscreen preview |
| <kbd>←</kbd> / <kbd>→</kbd> | Seek 5 seconds |
| <kbd>Enter</kbd> | Play selected cue |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Jump to selected |
| <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | First / last cue |
| <kbd>Shift</kbd> + <kbd>Esc</kbd> or <kbd>Ctrl/⌘</kbd> + <kbd>Esc</kbd> | Panic |
| <kbd>Esc</kbd> | Close menus and tool panels |
| <kbd>Ctrl/⌘</kbd> + <kbd>Z</kbd> | Undo (add <kbd>Shift</kbd> to redo) |
| <kbd>Ctrl/⌘</kbd> + <kbd>D</kbd> / <kbd>A</kbd> / <kbd>S</kbd> | Duplicate / select all / save |
| <kbd>Ctrl/⌘</kbd> + <kbd>U</kbd> | Expand / collapse selected cues |
| <kbd>Delete</kbd> | Remove selected (not while playing) |

Next and previous stop at the ends of the list unless **Loop Playlist** is on. Some system or browser shortcuts may override these.

## 🌐 Browser notes

- **Chrome or Edge** are recommended. Stream Deck (WebHID) and screen detection need them.
- Allow **pop-ups** so output windows can open.
- Codec support (H.264, HEVC, VP9) depends on your browser and OS.
- Media is stored in your browser. Project JSON files do **not** contain it. Use **Tools → Pro tools → Save show package** to move a show with its media, and keep your originals.
- Corner correction, MIDI assignments and Stream Deck keys are saved in the browser, not in the show file.
- **Broadcast**, **remote** and **backup** connect browsers directly after you exchange codes, and use a public Google STUN server to find a route.
- **AI assist** downloads its library from jsDelivr and its model from Hugging Face. The in-page engine needs WebGPU; you can choose Chrome's built-in AI instead where it is available.

## 🤝 Contributing

Issues and pull requests are welcome. Please say which browser and OS you tested on.

## 📄 License

Licensed under the [Apache License 2.0](LICENSE).
