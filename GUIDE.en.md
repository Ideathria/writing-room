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
