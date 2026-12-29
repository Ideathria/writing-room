# Writing Room｜寫作室

**A revision-first writing workspace for long-form fiction.**

**Current preview: v0.3.0-preview**

專為長篇創作者打造的私人寫作工作台：在同一個地方寫作、整理設定、與 AI 討論、逐段審稿，再由作者決定什麼才成為正文。

[English guide](GUIDE.en.md) · [繁體中文](GUIDE.zh-TW.md) · [简体中文](GUIDE.zh-CN.md) · [日本語](GUIDE.ja.md) · [한국어](GUIDE.ko.md) · [Español](GUIDE.es.md) · [Français](GUIDE.fr.md) · [Português](GUIDE.pt.md) · [Русский](GUIDE.ru.md) · [हिन्दी](GUIDE.hi.md) · [বাংলা](GUIDE.bn.md) · [العربية](GUIDE.ar.md) · [اردو](GUIDE.ur.md) · [Bahasa Indonesia](GUIDE.id.md)

## Screenshots｜實際操作畫面

All screenshots use fictional demonstration works. 所有畫面均使用虛構範例。

![Works dashboard](01-works.png)
![Numbered manuscript and review](02-writing.png)
![Independent work notes](03-notes.png)
![English writing interface](04-english.png)
![Per-work character profiles](05-characters.png)

## What makes it different｜為什麼要做寫作室？

An author wanted to stay immersed in a novel, not keep copying text into AI chats or checking which version was current. Writing Room grew out of that actual editing workflow: read the newest draft in context, point to a paragraph, discuss the change, and approve it only when it is right.

- **Many works, separate worlds.** Each project has its own draft, notes, character profiles, annotations, review candidates and saved versions.
- **Review without breaking the story.** Read the revised text continuously; expand older wording only when you need to compare it. Pending chapter indicators and individual confirmations help you find unfinished revisions.
- **Navigate precisely.** Chapter and paragraph numbers, search, chapter folding, latest-update jump, and reading-position preservation.
- **International UI.** 14 language choices, including right-to-left Arabic and Urdu. Some less common advanced dynamic messages still fall back to English. Chapter headings recognize common numbered formats across languages. Language changes never translate or modify your manuscript.
- **Keep control.** Author approval, conflict protection, backup snapshots and TXT export. Seven appearance themes and adjustable reading typography. Wind Courtyard is the default.

## New in v0.3｜新版功能

- **First-time setup:** choose one of 14 interface languages, see the actual local data folder and cloud-not-connected status, then create or import your first work. Existing users bypass the wizard.
- **Characters:** a dedicated tab alongside Manuscript and Notes, with independent name, profile, notes and image for each work. Up to 200 characters per work; JPG/PNG/WebP inputs up to 8 MB and 12 megapixels are converted to a local JPEG thumbnail (512 px longest edge, up to 350 KiB); the original image is not retained. Images load only in the character view.
- **Import:** choose UTF-8 TXT/Markdown (up to 800 KB) or paste manuscript text. Original and normalized text each have a 200,000 UTF-16 code-unit limit. Preview the complete manuscript and chapter/paragraph breakdown; preserve blank-line breaks or split each non-empty line. Existing chapter headings receive separators, without inventing new headings. Confirmation creates a new work; the original text, including BOM and line endings for files, is archived separately and downloadable. Cancel before confirmation without writing; existing works stay untouched.
- **Inline writing:** edit a working paragraph in place with its pencil button or add text at a chapter end. Save or cancel explicitly. Previous working text is saved as a version; outstanding review proposals and revision conflicts block overwrites. A save does not alter a separately finalized version.
- **Keyboard:** when the tab bar is focused, use arrow keys; Alt+1/2/3 switches Manuscript/Notes/Characters. Space/Shift+Space scrolls down/up in reading mode, without intercepting typing, IME or modal-dialog controls.
- **Local clock:** the header shows device-local time in 24-hour HH:mm, refreshed every minute without network access.

**繁體中文：** 初次引導增加語言、本機資料位置、雲端未綁定狀態與建立／匯入作品；已有作品不必重做。角色頁可獨立管理每部作品的姓名、簡介、筆記與本機縮圖。匯入 TXT／Markdown 或貼上文字，先看完整分章分段預覽，再確認建立新作品；原文另外保存並可下載，不會覆蓋已有作品。正文支援作者逐段原位編輯、章末追加、手動儲存／取消、自動保留前版與衝突保護。Alt+1/2/3 快速切換正文／筆記／角色；閱讀時 Space/Shift+Space 下／上翻頁。頂欄顯示本機時間。

**Storage remains local:** cloud synchronization is not yet implemented or connected. No external account, password, API subscription or automatic transfer is included. To make a manual backup, shut the program down normally before copying the entire data directory. Do not share a running database between computers, or treat manual backups as live sync.

**仍為本機儲存：** 雲端尚未綁定、沒有同步功能。請先正常結束程式，再將整個資料夾手動複製至欲備份的位置；勿讓多台電腦同時使用同一份資料庫。

## Appearance themes｜外觀主題

- Japanese Retro · Purple & Yellow · Backlight Invention · Black, White & Gray · Midnight Black & Gray · Macaron · **Wind Courtyard (default)**.
- 日系復古、紫黃、逆光發明、黑白灰、深夜黑灰、馬卡龍、**風之中庭（預設）**。

Theme names are localized for all 14 interface languages. An existing valid theme selection is retained; retired themes automatically fall back to Wind Courtyard without changing manuscripts, notes, versions or other preferences.

既有主題若仍可用就維持原本選擇；已移除的主題會改用風之中庭，不更改稿件、筆記、版本或其他偏好設定。

[Changelog / 版本紀錄](CHANGELOG.md)

## Desktop reading width｜桌面閱讀寬度

The desktop workspace now grows with the window. The reading toolbar offers **Wide (default)** or **Comfortable** line length; each work remembers its choice. The header remains fixed and mobile keeps its responsive layout.

桌面工作台跟隨視窗寬度；固定閱讀工具列可切換**寬版（預設）／舒適版**，設定按作品保存。頂欄固定，手機配置不變。

## The real author–AI workflow｜作者與 AI 如何共同修稿

The following example is fictional. It demonstrates a workflow used with a privately connected assistant; the public app does **not** include Dot, an AI subscription, speech recognition or a hosted AI backend.

1. Open a work, jump to the latest update and read the revised chapter as one continuous story.
2. Tell your assistant (by voice in your assistant app or in writing): “Chapter 3, paragraph 12: the captain has only known this child for one day. Make the reaction more restrained.” Paragraph numbers identify the spot, not an instruction to rewrite the whole chapter.
3. Use **AI 續寫 / Continue with AI** to save a continuation request locally. It does not send the request automatically. The assistant drafts only the requested edit. With a trusted local integration, it can submit a review candidate; without one, copy its suggested text into the work and use notes to keep track of changes. An assistant cannot automatically access this app just because you are chatting with it.
4. Read the revised paragraph in context; expand old wording if needed. Leave specific notes beside text that still needs work.
5. For review candidates, click the check mark on the paragraphs you accept. Unapproved suggestions stay pending; a saved version helps preserve earlier text. Wait for the saving status before closing.
6. Return to the latest update later. Switch works whenever needed; their notes and versions remain separate.

**The author stays in control of the final manuscript.** No automatic AI-generated prose becomes final merely because an assistant produced it.

## Windows quick setup｜Windows 快速安裝

- Download [Windows online setup](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-online.zip), extract it and double-click `Install.cmd`. If a compatible Node.js runtime is missing, it will ask before downloading the verified official runtime.
- The [offline Windows x64 package](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-offline-x64.zip) includes the official runtime, without separate Node installation.
- Package/backend smoke tests are part of release validation; native Windows installation acceptance is still pending. This is a ZIP-based setup, not a signed EXE or MSI. No administrative privileges or automatic system startup are intended.

解壓縮後雙擊 `Install.cmd`。線上版若缺少相容環境，會先詢問再下載官方執行環境；離線 x64 版內含官方執行環境。Windows 原生安裝流程仍待實機驗收。

[Release downloads / 版本下載](https://github.com/yszwf69rmc-blip/writing-room/releases/tag/v0.3.0-preview) · [SHA256 checksums](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/SHA256SUMS.txt)

## Get started｜手動啟動（各作業系統）

1. Install [Node.js](https://nodejs.org/) 22.13 or newer (24 LTS recommended).
2. Download [writing-room-source.zip](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-source.zip) and extract it.
3. In that folder run `npm start`.
4. Open `http://127.0.0.1:8787` in your browser, follow the first-time setup, then create or import a work.

Your database is local: `data/writing-room.sqlite` inside the source-run folder by default. The Windows setup stores its database separately at `%LOCALAPPDATA%\Writing Room\data` so updates preserve it. Stop the app normally before copying the entire `data` directory as a backup. Do not expose the local server to the Internet. No automatic cloud synchronization, external AI API, or shared account is included. See the language guides above for more details.

## Feedback and contact｜使用問題與合作

Please use [GitHub Issues](https://github.com/yszwf69rmc-blip/writing-room/issues) for questions, suggestions or reproducible bugs. Do not paste manuscripts, credentials or private personal information into public issues.

## Development and permissions

`npm test` builds the app and runs its local isolation tests using fictional test data. A trusted local review tool can optionally use a high-entropy `WRITING_ROOM_REVIEW_TOKEN`; without that token, review endpoints deny access. Never commit or share the token. Public source visibility is not a license for commercial reuse or redistribution; no license has been specified yet.
