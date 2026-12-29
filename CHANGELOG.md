# Changelog｜版本紀錄

## v0.3.0-preview — Onboarding, characters, manuscript import and inline writing

- Per-work character profiles, local compressed thumbnails and conflict-safe editing; no manuscript changes.
- First-run language, local storage disclosure, cloud-not-connected state, and first-work setup; existing users bypass onboarding.
- New interface labels localized across all 14 preview languages.
- Header displays local device time as HH:mm (24-hour), updated each minute, offline.
- Works dashboard: 12px form gaps preserve focus outline and prevent field/button collisions.
- Import existing UTF-8 TXT/Markdown or pasted text after preview; exact original archive, no invented chapters, new work only.
- Keyboard tab navigation, Alt+1/2/3, reading Space/Shift+Space.
- Inline author paragraph editing and chapter-end additions with snapshot, revision conflict and pending-review safeguards.
- Verified 21 automated tests, real desktop and mobile Chromium, local old-database migration and no external data transfer.

### 繁體中文
- 每部作品新增角色資料、縮圖上傳／更換／移除；各作品隔離儲存。
- 首次設定支援 14 語選擇、本機資料位置、雲端未綁定狀態、建立作品；已有作品跳過引導。
- 頂欄時鐘顯示本機 24 小時制 HH:mm、每分鐘更新，離線可用。
- 作品管理欄位與按鈕間保留 12px，避免焦點框重疊。
- 匯入既有 TXT、Markdown 或貼上文字，預覽分章分段，原文獨立保存，可取消而不寫入。
- Tab、方向鍵與 Alt+1/2/3 切換區域，Space 或 Shift+Space 閱讀翻頁。
- 作者段落原位編輯、各章追加段落與自動版本、衝突與待確認稿保護。
- 21 項自動化測試、桌面與手機 Chromium、舊資料庫遷移與零外部資料傳輸已驗證。

## v0.2.1-preview — Appearance themes and wider desktop reading

- Exactly seven appearance themes: Japanese Retro, Purple & Yellow, Backlight Invention, Black, White & Gray, Midnight Black & Gray, Macaron, and Wind Courtyard (default).
- Theme names use the current interface language for all 14 locales.
- Previously saved choices remain if still available. Removed or invalid selections fall back to Wind Courtyard; manuscripts, notes, saved versions, and unrelated preferences are unaffected.
- Desktop workspace is fluid. Wide (default, up to 1600px) and Comfortable (up to 960px) reading widths are remembered by work; fixed header and mobile layout are retained.
- Verification: all 8 automated tests passed; actual Chromium tested default, retired fallback, theme changes and persistence in every locale using fictional data. Windows native installation remains unverified.

### 繁體中文
- 七款配色限定為：日系復古、紫黃、逆光發明、黑白灰、深夜黑灰、馬卡龍、風之中庭（預設）。
- 14 種語言的主題名稱全部本地化。
- 已保存的有效主題會保留；淘汰或無效值改用風之中庭，不更改正文、筆記、版本或其他偏好。
- 桌面全螢幕正文可加寬，寬版／舒適版依作品保存；保留固定頂欄與手機響應式配置。
- 8 項自動測試通過，Chromium 以虛構作品驗證全部語言的主題選擇、遷移與保存；Windows 安裝仍待實機驗收。

## v0.2.0-preview — International preview

- Fourteen interface languages, common multilingual chapter heading detection, local-first writing workflow and Windows setup packages.
- 國際預覽首版：十四語言介面、多語言章節識別、本機修訂流程、Windows 安裝包。
