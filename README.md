# StageCue

\<p align="center">   \<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=38&duration=2500&pause=900&color=38BDF8&center=true&vCenter=true&width=650&height=75&lines=STAGECUE;PROFESSIONAL+SHOW+CONTROL;MULTIMEDIA+PLAYBACK+SYSTEM](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=700\&size=38\&duration=2500\&pause=900\&color=38BDF8\&center=true\&vCenter=true\&width=650\&height=75\&lines=STAGECUE;PROFESSIONAL+SHOW+CONTROL;MULTIMEDIA+PLAYBACK+SYSTEM)" alt="StageCue animated title" /> \</p>

\<p align="center">   \<strong>Professional Playback. Complete Show Control.\</strong> \</p>

\<p align="center">   A browser-based multimedia playback and show-control application for live events, AV technicians, and production operators. \</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/License-Apache%202.0-blue.svg](https://img.shields.io/badge/License-Apache%202.0-blue.svg)" alt="Apache 2.0 License">
&#x20; \<img src="[https://img.shields.io/badge/Platform-Web-brightgreen.svg](https://img.shields.io/badge/Platform-Web-brightgreen.svg)" alt="Web Platform">
&#x20; \<img src="[https://img.shields.io/badge/HTML5-Application-orange.svg](https://img.shields.io/badge/HTML5-Application-orange.svg)" alt="HTML5">
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-Vanilla-yellow.svg](https://img.shields.io/badge/JavaScript-Vanilla-yellow.svg)" alt="JavaScript">
&#x20; \<img src="[https://img.shields.io/badge/WebRTC-Supported-blueviolet.svg](https://img.shields.io/badge/WebRTC-Supported-blueviolet.svg)" alt="WebRTC">
\</p>

---

## Overview

StageCue is a standalone HTML application designed to bring multimedia playback and show-control functionality into a single browser-based environment.

Built for live production workflows, StageCue combines video, audio, image playback, cue management, output control, peer-to-peer streaming, and operator tools.

No backend server or application installation is required for basic operation.

\<!-- Optional animated project showcase -->

\<!-- Add your GIF at assets/stagecue-demo.gif -->

\<!--
\<p align="center">
&#x20; \<img src="assets/stagecue-demo.gif" width="900" alt="StageCue application demonstration">
\</p>
\-->

---

## Features

### Media Playback

- Video playback.
- Audio playback.
- Image playback.
- Drag-and-drop media import.
- Media thumbnails.
- Audio waveform generation.
- Cue duration display.
- Playback speed control.
- Volume and mute controls.
- Loop playback.
- Configurable loop count.
- In and Out points.
- Automatic next cue.
- Playback delay.
- Hold last frame.
- Cue transitions and fades.

### Cue Management

- Create and manage multimedia cue playlists.
- Reorder cues.
- Search and filter cues.
- Select, duplicate, and remove cues.
- Add cue notes.
- Assign cue colors and tags.
- Display cue duration.
- Export cue sheets to CSV.
- Import media through drag and drop.

### Video Inspector

**Image adjustments**

- Brightness.
- Contrast.
- Saturation.
- Hue.
- Grayscale.
- Blur.
- Opacity.

**Transform controls**

- Position.
- Scale.
- Rotation.
- Horizontal flip.
- Vertical flip.

**Display modes**

- Fit.
- Fill.
- Stretch.
- Original-size presentation.

**Transitions**

- Fade in.
- Fade out.
- Crossfade.

### Output Management

- Multiple output windows.
- Separate playback output.
- Configurable output resolution.
- Screen detection where supported.
- Fullscreen output.
- Independent output presentation.
- Canvas-based video and image rendering.

### WebRTC Streaming

StageCue includes peer-to-peer broadcasting functionality using WebRTC.

- Peer-to-peer output broadcasting.
- Manual connection using SDP offer and answer.
- Automatic connection between compatible same-browser tabs using BroadcastChannel.
- Video streaming through WebRTC.
- Audio routing through Web Audio where supported.
- Configurable frame rate.
- Configurable bitrate.
- Google STUN server support.

Default STUN server:

```text
stun:stun.l.google.com:19302
```

Manual connection is available for exchanging connection information between devices.

### Elgato Stream Deck Integration

WebHID-based Stream Deck integration on compatible browsers and devices.

- Stream Deck device connection.
- Configurable actions.
- Playback control.
- Cue control.
- Dynamic key feedback on supported models.
- Device-specific product ID handling.

**Note:** Compatibility depends on the Stream Deck model, browser support, device permissions, and available HID functionality.

### Production Tools

Additional tools for live operation:

- Black screen.
- Freeze output.
- Test pattern.
- Color overlay.
- Countdown timer.
- Manual fader.
- Audio meters.
- Waveform display.
- Emergency stop / panic control.

### Timeline and Timecode

- SMPTE-style timeline display.
- Configurable frame rate.
- Playback position tracking.
- Cue timing information.

### Project Management

- Save projects as JSON.
- Import previously saved projects.
- Store media locally in IndexedDB.
- Relink missing media files.
- Match missing media using filenames.
- Undo and redo operations.
- Local project persistence.

**Important:** Project JSON files contain project and cue information, not the actual media files. Media is stored separately in browser storage and may need to be relinked when opening a project on another device or browser.

---

## Technology Stack

\<p align="center">   \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)" alt="HTML5">   \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)" alt="CSS3">   \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript">   \<img src="[https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge\&logo=webrtc\&logoColor=white)" alt="WebRTC"> \</p>

| Technology            | Purpose                                    |
| --------------------- | ------------------------------------------ |
| HTML5                 | Application structure                      |
| CSS3                  | Interface and styling                      |
| JavaScript            | Application logic                          |
| Canvas API            | Video and image rendering                  |
| Web Audio API         | Audio processing and routing               |
| IndexedDB             | Local media storage                        |
| LocalStorage          | Local settings and persistence             |
| WebRTC                | Peer-to-peer streaming                     |
| WebHID                | Stream Deck integration                    |
| Window Management API | Display and window support where available |
| JSON                  | Project import and export                  |
| CSV                   | Cue sheet export                           |

No external application framework is required for the standalone version.

---

## Installation

### Option 1 — Run Directly

1. Download or clone the repository.
2. Open `stagecuef.html` in a supported browser.
3. Allow any requested device permissions.
4. Import your media and create a project.

### Option 2 — Run Through a Local Web Server

Some browser APIs require a secure context. Running through localhost is recommended.

Using Python:

```bash
python3 -m http.server 8080
```

Open:

```text
http://localhost:8080/stagecuef.html
```

---

## Browser Compatibility

For the best experience, use a recent version of:

- Google Chrome.
- Microsoft Edge.

Some features require browser-specific API support.

| Feature                     | Browser dependency    |
| --------------------------- | --------------------- |
| Video and audio playback    | HTML5 media support   |
| Local media storage         | IndexedDB             |
| Peer-to-peer streaming      | WebRTC                |
| Stream Deck                 | WebHID                |
| Advanced display management | Window Management API |
| Fullscreen output           | Fullscreen API        |

Actual compatibility depends on the operating system, browser version, hardware, and permissions.

---

## Roadmap

Potential future improvements:

- Expanded media format support.
- Improved multi-output management.
- Advanced cue automation.
- More Stream Deck actions and device support.
- Improved synchronization between playback devices.
- Enhanced timecode and external control integration.
- Additional transition and compositing options.
- Professional show-report and project export features.

---

## Important Notes and Limitations

- StageCue runs inside a browser environment.
- The browser tab must remain open while operating the application.
- Supported media codecs depend on the browser and operating system.
- WebRTC streaming depends on network connectivity and peer configuration.
- STUN support does not guarantee connectivity through every firewall or NAT configuration.
- WebHID requires a compatible browser and user permission.
- Browser storage can be cleared by the user or browser.
- Exported JSON projects do not contain the original media files.
- Some advanced display and device features may not work in every browser.

StageCue is intended as a browser-based production tool. Test the complete workflow and hardware configuration before using it in a live show.

---

## License

This project is licensed under the **Apache License, Version 2.0**.

You may use, modify, distribute, sublicense, and commercially use this software subject to the terms and conditions of the license.

See the [`LICENSE`](LICENSE) file for the complete license text.

**SPDX-License-Identifier:** `Apache-2.0`

Official license: [https://www.apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0)

---

## Disclaimer

StageCue is provided on an "AS IS" basis, without warranties or guarantees of any kind, to the extent permitted by applicable law.

Always test playback, outputs, connections, and control devices before using StageCue in a live production environment.

---

\<p align="center">
&#x20; \<strong>STAGECUE\</strong>
&#x20; \<br>
&#x20; Multimedia Playback & Show Control
&#x20; \<br>\<br>
&#x20; \<img src="[https://img.shields.io/badge/Built%20for-Live%20Production-38BDF8?style=for-the-badge](https://img.shields.io/badge/Built%20for-Live%20Production-38BDF8?style=for-the-badge)" alt="Built for live production">
\</p>
