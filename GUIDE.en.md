# Writing Room — User guide

Writing Room was shaped by a long-form author's real editing process. It keeps the story, research notes, review suggestions and version history together, while the author retains final control.

## Start

Install Node.js 22.13 or later, extract the source package, run `npm start` in its folder, and open `http://127.0.0.1:8787`. Create a work.

## Working with an assistant (fictional example)

1. Select a work. Jump to its latest update and read the revised chapter in context.
2. Speak or type to your trusted AI assistant: “Chapter 3, paragraph 12: the captain has known the child for only one day. Make the reaction more restrained.”
3. The assistant proposes exactly that change. A separately configured trusted local review integration can submit a pending candidate; otherwise, copy the suggestion manually and use notes to track it.
4. Read the latest wording in place. Expand the old wording for comparison if needed; annotate anything still wrong. Approve individual candidate paragraphs with the check mark; leave others pending.
5. Wait for saving to finish. Jump to the latest update when you return, or switch to another work. Drafts, notes and versions remain independent.

The public version does not include Dot, built-in AI, speech recognition or cross-device synchronization. The default database is local at `data/writing-room.sqlite`; stop the app before backing up the entire `data` folder. Never expose the database. Send questions and bugs to [Issues](https://github.com/yszwf69rmc-blip/writing-room/issues), without private information.

## Appearance themes

Seven themes are available (the last is the default):

- Japanese Retro
- Purple & Yellow
- Backlight Invention
- Black, White & Gray
- Midnight Black & Gray
- Macaron
- **Wind Courtyard**

A previously selected theme remains active if it is still available. Removed themes fall back to Wind Courtyard. Manuscripts, notes, versions and other preferences are unaffected.

## Desktop reading width

The desktop workspace grows with the window. The reading toolbar offers Wide (default) or Comfortable width, remembered per work; mobile layout is unchanged.

## v0.3: setup, characters and manuscript import

- First-time users choose their language, check the local data folder and create or import a work; returning users enter Works directly. Cloud is not connected and there is no synchronization or external login. Close the app normally before copying the entire data folder as a manual backup; never share one live database across computers.
- Characters is a tab beside Manuscript and Notes. Each work stores its own character names, profiles and notes (up to 200). Select a JPG/PNG/WebP image (up to 8 MB, 12 megapixels); only a local JPEG thumbnail is saved, at most 512 px on its longest edge and 350 KiB. Replace or remove the thumbnail; the original image isn't retained.
- In Works, select Import an existing work, choose a UTF-8 TXT/Markdown file (up to 800 KB) or paste text. The original and normalized text each have a 200,000 UTF-16 code-unit limit. Preview the full manuscript and chapter counts; preserve blank-line breaks or choose one paragraph per non-empty line. No chapter titles are invented. Confirm to create a new work; the original text is archived separately and downloadable. Cancel before confirmation without writing or overwriting existing works.
- Click the pencil next to a working paragraph to edit in place, or use the add-paragraph action at a chapter end. Save or cancel explicitly. The prior working version is preserved automatically; pending reviews and version conflicts block overwriting and keep your entered text.
- Use the arrow keys when focus is on the tab bar; Alt+1/2/3 switches Manuscript/Notes/Characters. Space/Shift+Space scrolls down/up in the reading area, without intercepting typing, IME or dialogs. The header displays local device time in 24-hour format.

## Windows setup

[Online setup ZIP](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-online.zip) · [Offline x64 setup ZIP](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-offline-x64.zip)

Extract the ZIP and double-click `Install.cmd`. The offline x64 package includes the official runtime; the online setup asks before downloading it if missing. This is a ZIP-based preview, not a signed EXE/MSI; native Windows installation acceptance remains pending.
