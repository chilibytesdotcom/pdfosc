# PDFOSC

<img src="public/PDFOSC_Logo.png" width="120" alt="PDFOSC Logo" />

PDFOSC is a PDF viewer and presenter with **Open Sound Control (OSC)**.
It is a short interface for a live show, a class, or an installation:
remote control from another device, and real-time page feedback while a presentation is running.

**Version 3.1.0** is one native desktop program (Rust, Pdfium). There is no browser inside it.
Version 1 was an Electron app that drew the PDF with PDF.js. That code is not part of version 3.
The OSC addresses are the same, so a controller from version 1 does not have to be rewritten.

With PDFOSC, you can:

- Control the presentation remotely with OSC commands
- Send real-time updates of the current page, the page count, and the presentation state
- Jump to the first page, the last page, or a typed page
- Use the common presentation shortcuts
- Show thumbnails, and zoom the page
- Go fullscreen on one monitor, or open a borderless projector on a second monitor
- Operator on a second screen: this window keeps the controls, the projector shows the live page
- Presenter on a second screen: this window shows the current page and the next page
- Cue, under Operator: a thumbnail click prepares a page here, Enter sends it
- Skip hidden pages. Next and previous pass over them. The counter stays the real PDF number
- Switch the theme, and check for a newer release without installing it from inside the app

Downloads: [Releases](https://github.com/chilibytesdotcom/pdfosc/releases) · guide: [HELP.MD](HELP.MD)

---

## Requirements

- **Windows 10** or later (x64), **macOS 13** or later (Apple Silicon and Intel), or **Linux** x64 with glibc 2.35 or later (for example Ubuntu 22.04 or later). On Linux, File → Open uses the desktop's file chooser through xdg-desktop-portal (standard on Ubuntu 22.04+ desktops); drag-and-drop and a path on the command line work without it
- A local network, or the same machine (`127.0.0.1`), if you use OSC
- An OSC controller. The Companion module is in stable: [companion-module-chilibytes-pdfosc](https://github.com/bitfocus/companion-module-chilibytes-pdfosc). 
  In Companion: Connections → Add Connection → search for “PDFOSC”.

Downloads, no installer:

- **`PDFOSC.dmg`** (macOS): drag PDFOSC to Applications. On the first launch, allow it in System Settings → Privacy & Security
- **`PDFOSC-windows-x64.zip`** (Windows): extract it and run `pdfosc.exe`
- **`PDFOSC-linux-x64.tar.gz`** (Linux): extract it and run `./pdfosc`. Keep `libpdfium.so` beside it

---

## 💬 Support

- **[GitHub Issues](https://github.com/chilibytesdotcom/pdfosc/issues)** — report a bug or request a feature
- **[HELP.MD](HELP.MD)** — keys, OSC, configuration, and problems in the room
- **[Releases](https://github.com/chilibytesdotcom/pdfosc/releases)** — download Latest

With an issue, include the OS, the PDFOSC version, and the steps.

---

## 📋 Version history

### v3.1.0

- `/pdfosc/presentation` only enters: it does nothing if a show is running, and resends the state
- The OSC Test sends state 2
- With Companion module 1.0.4: the OSC Test shows 99/99 but the green Test light stays off; on a 99-page PDF, or a show started on page 99, use Exit Presentation Mode — Toggle cannot end that show. A later module version fixes both.
- The first-run listen port never takes the output port
- Linux x64 release
- Updated third-party notices

### v3.0.2

- The projector shows the whole page at screen pixels
- The macOS projector covers the display

### v3.0.1

- Finder double-click opens a PDF
- License texts in the DMG and the zip

### v3.0.0

- Native app. Pdfium renders the page. The OSC addresses are unchanged
- One monitor, projector, Presenter, Cue, and hidden pages
- Thumbnails, zoom, theme, and a manual update check
- Companion module already in Companion stable

### v1.0.0

- First public release
- OSC control and page feedback
- PDF.js rendering inside Electron

---

**Help → Check Update** compares this version with GitHub Latest, as SemVer: a pre-release ranks below its release. An older or equal tag, including a version 1 tag, is Up to date. A newer tag shows a link to the release page, which opens when you click it. It does not download and it does not install. Failed means a network error, an unreadable body, a tag that is not a version, or a newer tag without a release page.

---

## 📄 License

PDFOSC is licensed under the [ISC License](LICENSE). Copyright ChiliBytes.

Third-party notices, including Pdfium (BSD-3-Clause and Apache-2.0) and the Ubuntu fonts: [THIRD_PARTY.md](THIRD_PARTY.md).

---

## 🙏 Acknowledgements

- **Developed and maintained by** [ChiliBytes](https://chilibytes.com)
- **PDF rendering by** [Pdfium](https://pdfium.googlesource.com/pdfium/) (BSD-3-Clause and Apache-2.0)
- **Interface by** [egui](https://github.com/emilk/egui) / [eframe](https://github.com/emilk/egui/tree/master/crates/eframe)
- **Version 1.0.0** used PDF.js and Electron. Those are not part of this program
