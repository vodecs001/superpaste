# SuperPaste (超级粘贴)

A quick-phrase pasting tool for Windows: double-tap Ctrl to summon the popup, pick an entry, and it is pasted for you. Supports text and image phrases, a LIFO continuous-input queue, and text formatting rules.

![icon](logo/superpaste.png)

> Freeware, closed source. Free to download, use and share. Reverse engineering and resale are not permitted.

## Features

- **Quick phrases**: organize frequently used text in groups, with memos, per-phrase hotkeys, date macros and queue macros
- **Image phrases**: store an image as a phrase; choosing it pastes the image into chats/documents (both PNG and bitmap clipboard formats are offered for broad app compatibility)
- **Double-tap Ctrl to summon**: the popup appears at the text caret; just type to search, Enter / click to paste (or copy only, configurable); Esc closes it
- **Continuous input (LIFO queue)**: queue a batch of texts, then press Ctrl+V repeatedly to paste them one by one (last in, first out); Ctrl+Shift+Z undoes a step
- **Text formatting**: case conversion, full/half-width conversion, newline/whitespace handling, wrap/per-line insertion (with a line-number macro), custom string/regex replacement
- **Import / Export**: one-click backup and restore in Settings (phrases including images, groups, rules and settings in a single JSON file)
- **Group sidebar**: hover a group in the popup's left sidebar to switch instantly
- **Multilingual UI**: 中文 / English / 日本語, applied immediately

## Install & Run

- Requirements: Windows 10 / 11 (x64). No .NET installation needed — the runtime is bundled
- **Installer**: run `超级粘贴-9.1.5-Setup.exe` and follow the wizard; auto-start with Windows is available in Settings
- **Portable**: just run `超级粘贴-9.1.5-便携版.exe`
- The app lives in the system tray. Double-click the tray icon for the main window; right-click for the menu
- Data is stored in `%APPDATA%\Paste\` (`data.json` / `settings.json` / `images\`) and is not removed on uninstall

## Basic Usage

### Summon & Paste

1. In any text field, **double-tap Ctrl** (or configure a custom hotkey in Settings)
2. When the popup appears, **just type to search**; use ↑↓ to select and Tab to switch tabs
3. **Enter or click** an entry: its content is copied and automatically pasted into the original field via Ctrl+V
4. **Esc**: close the popup anytime

Disable "auto paste on select" in Settings if you prefer to paste manually.

### Managing Phrases

- Main window (double-click tray icon) → "＋ New": type text, paste or drop images in the body, with memo, hotkey and group
- **Double-click an entry or right-click "Edit phrase"** to edit in a separate window; right-click also offers copy and delete
- Select entries to **move up/down**; groups can be created, renamed, deleted and reordered

### Mixed Text+Image Phrases

- **Text and images can live in one phrase**: type in the dialog's body area, **Ctrl+V a screenshot** or **drop image files** to attach them — multiple allowed, remove each with its × button
- On paste, the text goes in first as its own paste (some apps only take the image when text and image share one clipboard), then the images follow into the same input box in quick succession — if the target app is busy, pasting waits until it is ready so no image is dropped; text always comes before images
- Phrases with images show a thumbnail and a 🖼×N badge in lists
- Images travel with backups (embedded in the exported JSON)

### Per-phrase Hotkeys

Assign a hotkey (e.g. `Ctrl+Shift+1`) to a phrase and pressing it anywhere pastes that phrase directly, no popup needed.

### Continuous Input (LIFO Queue)

- Fill the queue via a queue-macro phrase (see below) or manually in the popup's queue tab
- While active, each Ctrl+V pastes the next item from the queue top; Ctrl+Shift+Z undoes a step

## Macro Syntax

Phrase text may contain macro tags starting with `<$SP_`:

(The app has an illustrated guide too: Settings → Macros → Macro usage…, each section with a "Copy macro code" button.)

| Tag | Description |
| --- | --- |
| `<$SP_HDATE>yyyy/mm/dd hh:nn:ss</$SP_HDATE>` | Replaced with the current date/time on paste (mm=month, nn=minute) |
| `<$SP_INCDAY>1</$SP_INCDAY>` | Date offset inside HDATE; also INCSEC/INCMIN/INCHOUR/INCMON/INCYEAR, negatives allowed |
| `<$SP_TQUEUE/>` + `<$SP_DT>item</$SP_DT>` | Queue macro: pasting the phrase starts continuous input with the listed items in order |
| `<$SP_LINE>%.3d<OFFSET>0</OFFSET></$SP_LINE>` | Line-number macro for per-line insertion in formatting rules |

## Settings

- **Summon method**: double-tap Ctrl (default) / custom hotkey / disabled; optional Shift double-tap for the phrases tab
- **Adaptive multi-column popup**: when on, the popup grows with entry count and spawns columns (the last column scrolls); when off, it is a fixed single column
- **Low-memory mode**: compacts memory while idle (on by default); turn it off for zero wake-up latency
- **System font**: the UI follows your system default font; no fonts are bundled
- **Language**: 中文 / English / 日本語

## Security Note

Released binaries are protected with code obfuscation (identifier renaming), anti-debugging and anti-tamper measures — standard software-protection techniques. Some security software may flag this; please add the app to its trust list.

---

Author: 言修
