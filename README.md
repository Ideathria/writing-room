# Writing Room｜寫作室

**A revision-first writing workspace for long-form fiction.**

**Current preview: v0.2.1-preview**

專為長篇創作者打造的私人寫作工作台：在同一個地方寫作、整理設定、與 AI 討論、逐段審稿，再由作者決定什麼才成為正文。

[English guide](GUIDE.en.md) · [繁體中文](GUIDE.zh-TW.md) · [简体中文](GUIDE.zh-CN.md) · [日本語](GUIDE.ja.md) · [한국어](GUIDE.ko.md) · [Español](GUIDE.es.md) · [Français](GUIDE.fr.md) · [Português](GUIDE.pt.md) · [Русский](GUIDE.ru.md) · [हिन्दी](GUIDE.hi.md) · [বাংলা](GUIDE.bn.md) · [العربية](GUIDE.ar.md) · [اردو](GUIDE.ur.md) · [Bahasa Indonesia](GUIDE.id.md)

## Screenshots｜實際操作畫面

All screenshots use fictional demonstration works. 所有畫面均使用虛構範例。

![Works dashboard](01-works.png)
![Numbered manuscript and review](02-writing.png)
![Independent work notes](03-notes.png)
![English writing interface](04-english.png)

## What makes it different｜為什麼要做寫作室？

An author wanted to stay immersed in a novel, not keep copying text into AI chats or checking which version was current. Writing Room grew out of that actual editing workflow: read the newest draft in context, point to a paragraph, discuss the change, and approve it only when it is right.

- **Many works, separate worlds.** Each project has its own draft, notes, annotations, review candidates and saved versions.
- **Review without breaking the story.** Read the revised text continuously; expand older wording only when you need to compare it. Pending chapter indicators and individual confirmations help you find unfinished revisions.
- **Navigate precisely.** Chapter and paragraph numbers, search, chapter folding, latest-update jump, and reading-position preservation.
- **International UI.** 14 language choices, including right-to-left Arabic and Urdu. Some less common advanced dynamic messages still fall back to English. Chapter headings recognize common numbered formats across languages. Language changes never translate or modify your manuscript.
- **Keep control.** Author approval, conflict protection, backup snapshots and TXT export. Seven appearance themes and adjustable reading typography. Wind Courtyard is the default.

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

- Download [Windows online setup](writing-room-windows-setup-online.zip), extract it and double-click the setup script. If a compatible Node.js runtime is missing, it will ask before downloading the verified official runtime.
- The [offline Windows x64 package](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.2.1-preview/writing-room-windows-setup-offline-x64.zip) includes the official runtime, without separate Node installation.
- The setup scripts and package/backend smoke tests have passed; native Windows installation acceptance is still pending. This is a ZIP-based setup, not a signed EXE or MSI. No administrative privileges or automatic system startup are intended.

安裝包可雙擊啟動安裝，不必另外手動下載 Node；離線 x64 版內含官方執行環境。已通過打包與本機後端測試，Windows 原生安裝流程仍待實機驗收。

## Get started｜手動啟動（各作業系統）

1. Install [Node.js](https://nodejs.org/) 22.13 or newer (24 LTS recommended).
2. Download [writing-room-source.zip](writing-room-source.zip) and extract it.
3. In that folder run `npm start`.
4. Open `http://127.0.0.1:8787` in your browser, create a work and start writing.

Your database is local: `data/writing-room.sqlite` inside the source-run folder by default. The Windows setup stores its database separately at `%LOCALAPPDATA%\Writing Room\data` so updates preserve it. Stop the app normally before copying the entire `data` directory as a backup. Do not expose the local server to the Internet. No automatic cloud synchronization, external AI API, or shared account is included. See the language guides above for more details.

## Feedback and contact｜使用問題與合作

Please use [GitHub Issues](https://github.com/yszwf69rmc-blip/writing-room/issues) for questions, suggestions or reproducible bugs. Do not paste manuscripts, credentials or private personal information into public issues.

## Development and permissions

`npm test` builds the app and runs its local isolation tests using fictional test data. A trusted local review tool can optionally use a high-entropy `WRITING_ROOM_REVIEW_TOKEN`; without that token, review endpoints deny access. Never commit or share the token. Public source visibility is not a license for commercial reuse or redistribution; no license has been specified yet.
