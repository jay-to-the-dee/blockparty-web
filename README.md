# Blockparty Lite (web)

**The lite, in-browser version of [Blockparty](https://github.com/jay-to-the-dee/blockparty):**
just Clementine's **block analyzer** (the blue spectrum display from Amarok
1.4 / Clementine), driven by a live microphone, a browser tab or system audio.
Nothing to install, so it's the quickest way to try it.

**The full app** ([download](https://github.com/jay-to-the-dee/blockparty/releases/latest),
macOS, Windows and Linux) has much more: all of Clementine's analyzers, Amarok
1.4's three OpenGL ones (3D Bars, Swirls, Bouncing Balls), Strawberry's
WaveRubber, system audio capture on every platform, and Touch Bar support.

**Try it: https://jay-to-the-dee.github.io/blockparty-web/** (Chrome or
Edge; click *Start microphone*).

## The page: `index.html`

![Web prototype reacting to a test sine sweep](docs/web-prototype.png)

A single self-contained file, no dependencies. It is a line-for-line
JavaScript translation of Clementine's `fht.cpp`, `analyzerbase.cpp` and
`blockanalyzer.cpp`. It does not use the browser's own FFT, which smooths and
scales differently, so the motion matches the original. (Checked: the JS
Hartley transform matches the C++ to within float rounding on the same input.)

Use it online at the link above, or open the file in **Chrome** (on the Mac:
drag it onto Chrome, or *File → Open File*); Chrome allows microphone access
from a local file, Safari does not.
Click **Start microphone** and allow access.

| Control | |
|---|---|
| Input | any audio input; the choice is remembered |
| Tab / system audio… | capture a browser tab's audio (tick *Share tab audio* in the picker) |
| Gain | −12 to +36 dB before the analyzer (default 0 dB, as in Clementine) |
| Framerate | Clementine's 20 / 25 / 30 / 60 fps, Amarok 1.4's 50 fps (the default), and your display's own rate if it's different |
| Block size | 1× is Clementine's 4×2 px blocks; 2× and 3× for big screens |
| Colours | the desktop app's 14 themes: Classic (Qt Fusion's palette, `#efefef` / `#308cc6`, as in Clementine), Dark, Psychedelic (Clementine's frequency-driven colours), Hi-Fi Display, Amber Terminal, Green Phosphor, Synthwave, Ultraviolet, Deep Sea, Sunset, Forest, Monochrome, Paper & Ink, Rose |
| Keys | Space pause · F fullscreen · H hide the control bar |

## System audio as the source

- **Linux (PipeWire):** run `tools/linux-system-audio.sh` and pick **System
  audio** in the Input list. (Chrome hides PipeWire's "Monitor of …" inputs;
  the script turns the output monitor into an ordinary input.)
- **Mac:** *Tab / system audio…* captures a Chrome tab reliably; whole-system
  audio depends on the Chrome and macOS versions. For everything, install the
  free [BlackHole](https://existential.audio/blackhole/) driver, make a
  Multi-Output Device (speakers + BlackHole) in Audio MIDI Setup, and pick
  BlackHole as the input.

## Credits and licence

The analyzers began in **Amarok 1.4**, the KDE music player, by Max Howell,
Mark Kretschmann and Stanislav Karchebny, with Melchior Franz's fast Hartley
transform. **Clementine** grew out of Amarok 1.4 and carried them forward;
its analyzer code is by David Sansome, John Maguire, Mark Furneaux, Krzysztof
Sobiecki, Andrew Reading and other Clementine contributors.

GPL-3.0-or-later, inherited from Clementine.
