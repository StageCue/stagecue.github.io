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
  <a href="#️-keyboard-shortcuts">Shortcuts</a> ·
  <a href="#-browser-notes">Browser notes</a>
</p>

<p align="center">
  <img src="assets/playback.svg" alt="Cues advancing from the playlist to the program output" width="100%">
  <br><sub>Animated illustration, not a screenshot</sub>
</p>

## 🚀 Quick start

No install, no dependencies.

To host it on GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select your main branch and `/ (root)`.

```bash
git clone <your-repo-url>
cd <your-repo-folder>
python3 -m http.server 8000
```

Open <http://localhost:8000>. You can also double-click the file, but some browser features may be limited that way.

1. Create a project and pick 1 to 4 output screens.
2. Drop media onto the playlist, or click **Add demo cues**.
3. Open an output window, drag it to your second display and double-click for fullscreen.
4. Press <kbd>Space</kbd>.

## ✨ Features

| | |
|---|---|
| 🎬 **Cue list** | Video, audio and stills, drag to reorder, search, filter, colour tags, undo/redo |
| ⏱️ **Timing** | SMPTE timecode (24, 25, 29.97, 30), in/out points, loops, auto-next, delays |
| 🎚️ **Transitions** | Crossfades, fade in/out, main fader, panic |
| 🎨 **Inspector** | Position, scale, rotation, flip, fit, brightness, contrast, saturation, hue, blur |
| 🖥️ **Outputs** | Multiple output windows with per-screen resolution |
| 🛑 **Operator tools** | Black, freeze, test pattern, solid colour, countdown, emergency stop |
| 📡 **Broadcast** | Peer-to-peer WebRTC to another browser |
| 🎛️ **Stream Deck** | Assignable keys over WebHID |
| 💾 **Projects** | Autosave, JSON save/open, media relink, CSV cue sheet |

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Play / pause |
| <kbd>S</kbd> | Stop |
| <kbd>N</kbd> / <kbd>P</kbd> | Next / previous cue |
| <kbd>L</kbd> | Loop current cue |
| <kbd>F</kbd> | Fullscreen preview |
| <kbd>←</kbd> / <kbd>→</kbd> | Seek 5 seconds |
| <kbd>Enter</kbd> | Play selected cue |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Jump to selected |
| <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | First / last cue |
| <kbd>Ctrl/⌘</kbd> + <kbd>Esc</kbd> | Panic |
| <kbd>Ctrl/⌘</kbd> + <kbd>Z</kbd> | Undo (add <kbd>Shift</kbd> to redo) |
| <kbd>Ctrl/⌘</kbd> + <kbd>D</kbd> / <kbd>A</kbd> / <kbd>S</kbd> | Duplicate / select all / save |
| <kbd>Delete</kbd> | Remove selected (not while playing) |

Some system or browser shortcuts may override these.

## 🌐 Browser notes

- **Chrome or Edge** are recommended. Stream Deck (WebHID) and screen detection need them.
- Allow **pop-ups** so output windows can open.
- Codec support (H.264, HEVC, VP9) depends on your browser and OS.
- Media is stored in your browser. Project JSON files do **not** contain it, so keep your originals.
- **Broadcast** sends the program output to the viewer you connect, and uses a public Google STUN server to find a route.

## 🤝 Contributing

Issues and pull requests are welcome. Please say which browser and OS you tested on.

## 📄 License

Licensed under the [Apache License 2.0](LICENSE).
