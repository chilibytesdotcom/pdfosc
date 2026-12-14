# PDFOSC Help Guide

<div>
<h2>Welcome to PDFOSC</h2>
<img src="public/PDFOSC_Logo.png" width="100" alt="PDFOSC Logo" align="left"/>

</br>
This guide is for <b>PDFOSC 3.1.0</b>, the native PDF viewer with Open Sound Control.</br>
Use it for a live show, a class, or an installation.</br>
Version 1 was an Electron app with PDF.js. The OSC addresses below are the same ones.</br>
Downloads: <a href="https://github.com/chilibytesdotcom/pdfosc/releases">Releases</a>.
</div>

</br>

---

## Getting Started

### System requirements

- Windows 10 or later (x64), macOS 13 or later (Apple Silicon and Intel), or Linux x64 with glibc 2.35 or later (for example Ubuntu 22.04 or later). On Linux, File → Open uses the desktop's file chooser through xdg-desktop-portal (standard on Ubuntu 22.04+ desktops); drag-and-drop and a path on the command line work without it
- A graphics driver that works with the GPU: PDFOSC draws through wgpu
- A local network, or the same machine (`127.0.0.1`), if you use OSC
- An OSC controller. The Companion module is in stable: [companion-module-chilibytes-pdfosc](https://github.com/bitfocus/companion-module-chilibytes-pdfosc). In Companion, add a connection and search for “PDFOSC”.

### Installation and first launch

Download the [latest release](https://github.com/chilibytesdotcom/pdfosc/releases) for your machine. There is no installer.

| Download | Install |
|----------|---------|
| **`PDFOSC.dmg`** (macOS) | Open it and drag PDFOSC to Applications. On the first launch, allow it in **System Settings → Privacy & Security** |
| **`PDFOSC-windows-x64.zip`** (Windows) | Extract it and run `pdfosc.exe` |
| **`PDFOSC-linux-x64.tar.gz`** (Linux) | Extract it and run `./pdfosc`. Keep `libpdfium.so` beside it |

Then **launch** PDFOSC and **open** a PDF.

A launch with no file shows a short welcome, then an empty canvas. You can also pass a `.pdf` path on the command line (“Open with”). On macOS, a double-click on a PDF in Finder opens it too.

**Note:** Password-protected PDFs are refused with “Password-protected PDF: remove the protection before using it.” On macOS, AppleDouble names (`._….pdf`) are hidden in the open panel and are not opened from the command line either. A PDF that fails to open closes the current one and stops a running show.

### Opening PDF files

| How | Action |
|-----|--------|
| **File menu** | File → Open PDF… |
| **Toolbar** | Open button |
| **Keyboard** | `O` or `Ctrl/Cmd+O`, including while a presentation is running |
| **Drag and drop** | Drop a PDF onto the window |

---

## Keyboard navigation

Keyboard shortcuts are ignored while the OSC settings, Help, About, or Check Update is open.

### Basic navigation

| Key | Action |
|-----|--------|
| **Space** | Next page |
| **Backspace** | Previous page |
| **←** / **Page Up** | Previous page |
| **→** / **Page Down** | Next page |
| **↑** / **↓** | Previous page / next page |
| **Home** | First page |
| **End** | Last page |
| **Digits + Enter** | Jump to that page. Typed digits are dropped after 2 seconds without a key |

### Advanced

| Key | Action |
|-----|--------|
| **Ctrl/Cmd + ↑** | First page |
| **Ctrl/Cmd + ↓** | Last page |
| **+** / **=** | Zoom in, 10% steps, up to 400%. Off during single-screen presentation and in the presenter view |
| **-** | Zoom out, down to 10% |
| **O** / **Ctrl/Cmd+O** | Open a PDF |
| **H** | Help |
| **Ctrl/Cmd+Q** | Quit |

### Presentation keys

| Key | Action |
|-----|--------|
| **P** or **Ctrl/Cmd+L** | Enter presentation. While a show runs, they leave it: single-screen or projector, from the main window or the projector |
| **Esc** | Leave single-screen presentation, close the projector, or close a modal |

---

## Presentation

| Setup | What you see |
|-------|----------------|
| **One screen** | The main window goes fullscreen and shows the page only. OSC and keys still move the page. **Config → Mode** is saved and waits for a second screen |
| **Second screen, Operator** | Default. A borderless **PDFOSC — Projector** window opens on the other display and shows the live page. This window keeps the controls and stays a normal window for as long as the projector exists. A thumbnail click sends that page to the projector |
| **Second screen, Presenter** | The preference is **Config → Mode → Presenter** and it is remembered. The projector still shows the current page only. The main window becomes a borderless console that covers the main display (never system fullscreen). It shows the current page and the next page, with `current / total` above. Next is the next visible page. On the last visible page the next slot reads **No more pages** |

A mirrored display is not a second screen: with a mirror, PDFOSC uses the one-screen path. The menus are off while a show runs.

| Control | Behavior |
|---------|----------|
| **Cue** | The check under **Operator**. It applies with the projector open; with the projector closed, a thumbnail click goes live. A thumbnail click prepares that page on this window and does not send it. While the page here is not the page on air, a blue edge runs round this window's page area. Enter puts it on the projector. A second click on that page, or a click on the page on air, clears the preparation. Arrows, Space, Home, End, and OSC move only the page on air. The check is disabled while Presenter is selected, and the stored value stays |
| **Hidden pages** | The button beside Thumbnails. It is red while on. On, next and previous skip hidden pages, and a right-click on a thumbnail hides or shows that page (**Hide page** / **Show page**). A hidden thumbnail is dimmed and its number is faded. The counter stays the real PDF number. Home, End, and a typed number still land on a hidden page. Turning the button off shows every page and leaves the saved list in place |
| **Thumbnails** | They follow the page on air. After you scroll the list, it returns about 3 seconds after you stop. With Cue off, the current page has a gray frame. With Cue on during the show, red is the page on air and blue is the page prepared on this window |

---

## OSC remote control

The listener binds `0.0.0.0`. Any device that can reach the machine can send a command. There is no password. Use a dedicated show network or a firewall when the LAN is not yours alone.

**Press only:** a command runs when the message has no arguments, or when the first argument is a press: a number greater than 0, or `true`. `0`, negative numbers and `false` (button release) are ignored, so a press-and-release controller advances one page. Any other argument type counts as a press. Bundles are accepted.

### Commands

Default listen port: UDP `55550`.

| Address | Action |
|---------|--------|
| `/pdfosc/next` | Next visible page. Hidden pages are skipped |
| `/pdfosc/prev` | Previous visible page. Hidden pages are skipped |
| `/pdfosc/firstpage` | First page, hidden or not |
| `/pdfosc/lastpage` | Last page, hidden or not |
| `/pdfosc/presentation` | Enter presentation, if a PDF is open. Does nothing if a show is running; resends state (`current, total, 3`) |
| `/pdfosc/exitpresentation` | Leave presentation. With no show running, resends the reset (`0, 0, 1`) |
| `/pdfosc/version` | The app replies `/pdfosc/version <string>` to the sender's address and port, not to the output target |

`/pdfosc/exitpresentation` is the only OSC command that ends a show. There is no `/pdfosc/goto`: a typed page jump is keyboard only.

### Feedback

Sent to the output target, default `127.0.0.1:55551`. UDP can drop packets. They leave the app in order.

| Address | Value |
|---------|--------|
| `/pdfosc/current` | Current page (integer) |
| `/pdfosc/total` | Page count (integer) |
| `/pdfosc/state` | `1` idle, `2` test, `3` presentation. `0` is never sent |

| When | Sent |
|------|------|
| **Enter presentation** | current, total, `3` |
| **Page change during a show** | current only |
| **Exit, a failed open, app start and app exit** | `0`, `0`, `1` |
| **PDF opened, OSC settings closed** | The real state: `0`, `0`, `1` at rest, current, total, `3` during a show |
| **Test** | `99`, `99`, `2` |

---

## Configuration

**Config** stays open while you change Theme, Mode or Cue.

| Row | What it does |
|-----|----------------|
| **Theme: Dark** or **Theme: Light** | The theme that is on. Click to flip. With no settings file the theme is light |
| **Mode** | **Operator** or **Presenter**. Operator is the window with the controls. Presenter, with a second monitor, shows the current page and the next page. One screen keeps the choice and does not apply it |
| **Cue** | Under Operator. See Presentation above |
| **Clear Data → Clear this data** | Deletes the saved hidden-page data for the open file |
| **Clear All Data** | Deletes it for every opened file, including this one. The Hide Pages switch stays as it is |

The lists are in `hidden-pages.json`, next to `config.json`, keyed by the PDF's path. A file not opened for 180 days is dropped from the list. Replacing the app leaves the folder in place:

| OS | Folder |
|----|--------|
| macOS | `~/Library/Application Support/com.pdfosc.pdfosc` |
| Windows | `%APPDATA%\pdfosc\pdfosc\config` |
| Linux | `~/.config/pdfosc` |

### OSC settings

**Config → OSC…** opens **OSC Settings**.

| Setting | What it does |
|---------|----------------|
| **IP Address** (Output Settings) | Where feedback goes (IPv4). Default `127.0.0.1`. Empty means `127.0.0.1`. An address that is not four decimal numbers turns feedback off until you fix it here; it never becomes `127.0.0.1` |
| **Output Port** | Feedback destination. Default `55551` |
| **Listen Port** | UDP port for commands. Default `55550`. On a first run (no `config.json`), if `55550` is busy, the app tries **55550–55560**, skipping the output port |
| **Test** | Sends current `99`, total `99`, state `2`, so you can see the receiver move |
| **Save** | Applies the new settings only after the new listen port is actually bound. If the bind fails, the previous listener and the previous settings stay |

The listen port must be non-zero and different from the output port.

---

## Check Update and About

**Help → Check Update** asks GitHub for the Latest release and compares it with this build. It does not run at startup, and it does not run during a presentation. It links to the release page; the page opens when you click the link. It does not download and it does not install.

| Notice | Meaning |
|--------|---------|
| **Checking** | The request is in flight |
| **Up to date** | Latest is this version or older. The notice hides itself after a few seconds |
| **A newer tag** | Shown as a link to the release page. The notice stays until you dismiss it |
| **Failed** | The network fails, the body cannot be read, the Latest tag is not a version number (`3.1.0` or `v3.1.0`), or a newer tag has no release page |

Versions compare as SemVer, and a pre-release suffix counts: it ranks below its release. For a 3.0.2 build, `v3.0.2-rc.1` is Up to date and `v3.0.3-beta` is an update. A readable version 1 tag is Up to date. A release page outside this repository is replaced by this repository's releases page.

The version and the build id are in the Help window (**H**), **Support → About**, on every OS. **Help → About PDFOSC** shows them too, with links to chilibytes.com and the GitHub repository.

---

## Troubleshooting

### Application

**PDFOSC will not start**  
Use a build for your machine (macOS universal, Windows x64, Linux x64). Check that the OS is in the range above, and update the graphics driver. On Linux, keep `libpdfium.so` in the same folder as `pdfosc`.

**A PDF will not open**  
Try another viewer, and check that you can read the file. Remove a password. The message is “Password-protected PDF: remove the protection before using it.” Copy the file onto a local disk. Names that start with `._` are skipped on purpose.

**The window freezes on a heavy page**  
The page is drawn on the interface thread. After that page is on screen, the neighbors are prepared on later frames.

### OSC

**OSC commands do nothing**  
Open **Config → OSC…** and confirm the Listen Port. Confirm the firewall, and that the controller is aimed at this machine. A release value (`0`, a negative number or `false`) is ignored.

**There is no feedback**  
Feedback for the live page is sent in presentation (`state` 3). Press **Test**. It sends `99 / 99 / 2`. Check the IP Address and the Output Port.

**Companion module 1.0.4 (the version Companion ships today) with PDFOSC 3.1.0**  
The OSC Test shows 99/99 but the green Test light stays off. On a 99-page PDF, or a show started on page 99, use Exit Presentation Mode: Toggle cannot end that show. A later module version fixes both.

### Presentation

**The projector is missing or on the wrong screen**  
The app looks for a display that is not the primary one. A mirrored display does not count. One monitor uses fullscreen on the main window instead. On Windows, two monitors with different scaling can still place the projector window badly: reconnect the display or restart the app.

**You cannot leave presentation**  
**Esc**, **P** or **Ctrl/Cmd+L**, on the main window or on the projector. OSC `/pdfosc/exitpresentation`.

---

## Getting help

- **[Repository](https://github.com/chilibytesdotcom/pdfosc)** — this program (also **Help → Documentation**)
- **[Releases](https://github.com/chilibytesdotcom/pdfosc/releases)** — downloads
- **[Issues](https://github.com/chilibytesdotcom/pdfosc/issues)** — bugs and requests (also **Help → Issues**)

Before opening an issue: read this guide, note the OS and the PDFOSC version, write the steps that show the problem, and try another PDF to see whether the file is the cause.

---

## Version information

This guide describes **PDFOSC 3.1.0**.
Version 1.0.0 was the Electron and PDF.js release. Its OSC addresses are still the ones in this guide.

For the latest builds, visit the [repository](https://github.com/chilibytesdotcom/pdfosc) and [Releases](https://github.com/chilibytesdotcom/pdfosc/releases).

PDFOSC is licensed under the [ISC License](LICENSE). Third-party notices: [THIRD_PARTY.md](THIRD_PARTY.md).

<div align="center">
  <b>© <a href="https://chilibytes.com" target="_blank">ChiliBytes.com</a></b>
</div>
