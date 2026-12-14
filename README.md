<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Lazy Commander icon">
</p>

<h1 align="center">Lazy Commander</h1>

<p align="center">
  A keyboard-first, dual-pane file manager for macOS.<br>
  For everyone who misses Total Commander on the Mac.
</p>

<p align="center">
  <a href="https://github.com/bistcz-ops/lazy-commander/releases/download/v1.0.0-beta.1/LazyCommander-1.0.0-beta.1-arm64.dmg"><img src="assets/download-en.svg" width="360" alt="Download Lazy Commander for macOS (DMG)"></a><br>
  <sub>1.0 Public Beta 1 · 6 MB · <a href="#download-and-install">How to open it the first time</a></sub>
</p>

<p align="center">
  🇬🇧 <b>English</b> · <a href="README.cs.md">🇨🇿 Čeština</a>
</p>

<p align="center">
  <a href="https://github.com/bistcz-ops/lazy-commander/releases"><img src="https://img.shields.io/github/v/release/bistcz-ops/lazy-commander?include_prereleases&label=download" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-blue" alt="macOS 12 or later">
  <img src="https://img.shields.io/badge/Apple%20Silicon-native-brightgreen" alt="Apple Silicon native">
  <img src="https://img.shields.io/badge/price-free-orange" alt="Free">
</p>

![Lazy Commander: Downloads in the left panel, Documents in the right panel](assets/screenshots/main-en-light.png)

---

## Why Lazy Commander?

- **Two panels, hands on the keyboard.** F3–F8, Tab, Ctrl and Option shortcuts work the way you remember them from orthodox file managers. The usual macOS Cmd shortcuts work too.
- **Fast and native.** Written in Rust, it starts instantly. Copying, moving and deleting run in the background with a progress bar and a Cancel button, so the window never freezes.
- **Made for the modern Mac.** Deleting goes to the Trash (with Put Back). Share files over AirDrop, Mail, Messages or Tailscale, preview them with Quick Look, and drag and drop to and from any app.
- **Aware of your cloud storage.** Google Drive, OneDrive, Dropbox and iCloud Drive show which files are on your Mac and which are online-only. Keep files local or free up space with one click, and see folder sizes without downloading anything.
- **Private by design.** No telemetry, no analytics, no network code. Lazy Commander never connects to the internet on its own.

## Features

**Navigation**
- Dual panes with *Details*, *Brief* and *Icons* views and adjustable columns
- Tabs in each pane, with locked tabs and an overflow menu
- Directory hotlist (bookmarks), history back and forward, quick drive and place bar with eject
- Natural sorting that understands numbers and diacritics
- Your tabs, bookmarks and settings are restored on every launch

**File operations**
- Copy (F5), Move (F6) and Delete (F8) run in the background with progress and Cancel
- Folders merge safely and symlinks are preserved
- Inline rename (Shift+F6) that selects only the name, without the extension
- Multi-Rename Tool (Ctrl+M) with masks, find and replace, and case conversion
- Pack and unpack ZIP archives (Option+F5 / Option+F9)
- Select files by pattern (`+`, `-`, `*`), compare directories, calculate folder sizes

**Viewing and search**
- Built-in viewer (F3) for text, hex and images, and Quick View (Ctrl+Q) with Quick Look previews of PDF, Office, iWork and more
- Built-in text editor (F4)
- Quick search by typing, instant filter (Ctrl+S), Find Files (Option+F7)
- Built-in command line that starts in the current folder

**macOS and cloud**
- Open Terminal or iTerm here, Open With, Reveal in Finder
- Cloud status badges with Keep Local and Free Up Space actions
- One-click access to the Full Disk Access settings

**Look and feel**
- Light and dark themes, including a retro blue theme
- Customizable keyboard shortcuts
- 7 languages, plus your own language packs

## Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| `Tab` | Switch panes | `Ctrl+T` | New tab |
| `F3` | View | `Ctrl+W` | Close tab |
| `F4` | Edit | `Ctrl+U` | Swap panes |
| `Shift+F4` | New text file | `=` | Target = source |
| `F5` | Copy | `Ctrl+D` | Directory hotlist |
| `F6` | Move | `Ctrl+Q` | Quick View |
| `Shift+F6` | Rename | `Ctrl+S` | Instant filter |
| `F7` | New folder | `Ctrl+H` | Hidden files |
| `F8` | Delete (to Trash) | `Ctrl+L` | Folder size |
| `Option+F7` | Find files | `Shift+F2` | Compare directories |
| `Ctrl+M` | Multi-Rename Tool | `Option+F5` / `Option+F9` | Pack / unpack ZIP |
| `Option+←` / `Option+→` | History back / forward | `F1` | All shortcuts |

## Screenshots

**Dark theme.** Six built-in themes, from classic light to retro blue.

![Lazy Commander in the dark theme](assets/screenshots/main-en-dark.png)

**Keyboard shortcuts.** Every action can be remapped in Configuration.

![Keyboard shortcuts in Configuration](assets/screenshots/settings-hotkeys-en.png)

## Download and install

1. Download the `.dmg` with the green button above, or the latest one from **[Releases](https://github.com/bistcz-ops/lazy-commander/releases)**.
2. Open it and drag **Lazy Commander** to **Applications**. Always start it from the Applications folder, not directly from the disk image.

> [!IMPORTANT]
> **First launch: macOS blocks the app the first time.** This beta is not yet notarized by Apple, so macOS says it cannot verify Lazy Commander. Unblock it once and it opens normally from then on:
>
> 1. In the dialog, click **Done**, not *Move to Trash*.
> 2. Open **System Settings → Privacy & Security** and scroll down.
> 3. Next to Lazy Commander, click **Open Anyway** and confirm with your password or Touch ID.
> 4. Start Lazy Commander again from the Applications folder.

3. **Recommended:** give Lazy Commander **Full Disk Access** (System Settings → Privacy & Security → Full Disk Access) so it can browse all your folders without repeated permission prompts. The app has a shortcut to this setting in its Configuration.

**Requirements:** macOS 12 Monterey or later, and a Mac with Apple Silicon (M1 or newer). Intel Macs are not supported yet.

## Languages

English, Čeština, Slovenčina, Deutsch, Polski, Español and Français. All seven are fully translated.

Want Lazy Commander in your language? In the app, open **Configuration → Language → Export Template**, translate the `.lng` file and send it in a [translation issue](https://github.com/bistcz-ops/lazy-commander/issues/new/choose). Translators are credited in the app.

## Privacy

Lazy Commander contains no telemetry, no analytics and no network code. Files leave your Mac only when you explicitly send them with AirDrop, Mail, Messages or Tailscale. Settings are stored locally in `~/Library/Application Support/LazyCommander/`. Details are in [PRIVACY.md](PRIVACY.md).

## Bugs, ideas and contact

Please use [Issues](https://github.com/bistcz-ops/lazy-commander/issues). When attaching screenshots, check that they don't show any personal information (file names, user names, paths).

For anything else (licensing, business, press), write to **hello@lazycommander.app**.

## Is it free?

Yes. **Lazy Commander 1.x is free** for personal and commercial use. Future major versions may offer an optional paid license, but any version you already have stays free forever.

For now, the best way to support the project is to ⭐ star this repository and tell your friends.

## FAQ

**Is this Total Commander for Mac?**
No. Lazy Commander is an independent app inspired by classic orthodox file managers. It is not affiliated with Total Commander or its author.

**Where is the source code?**
Lazy Commander is closed source. This repository hosts the downloads, documentation and the issue tracker.

**Why “Lazy”?**
Because the fastest way to manage files is to never reach for the mouse.

## License

Lazy Commander is freeware. See [LICENSE.md](LICENSE.md). It uses open-source components under their own licenses (MIT, Apache-2.0 and others), which are listed in the app.

---

<sub>Lazy Commander is an independent project. It is not affiliated with, endorsed by, or sponsored by Ghisler Software GmbH or the makers of any other file manager. Total Commander is a product of Ghisler Software GmbH. All other product names and trademarks are the property of their respective owners.</sub>
