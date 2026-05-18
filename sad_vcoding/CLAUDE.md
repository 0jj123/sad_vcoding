# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 開發方式

無任何建構工具或套件管理器。直接在瀏覽器開啟 `index.html` 即可執行。

## 架構概覽

單一 `index.html` 檔案，包含內嵌 CSS、HTML 與 Vanilla JS，**無框架、無後端**。

### 頁面路由

透過 `showPage(name)` 切換頁面——函式將所有 `.page` div 移除 `active` class，再對目標加上。頁面名稱對應 `id="page-{name}"` 元素：`share`（首頁）、`auth`（登入/註冊）、`home`（個人主頁）、`write`（發文）。

### 狀態管理

全域變數 `currentUser`（物件或 null）為唯一登入狀態依據。三個 localStorage key：
- `puli_users` — `{ [id]: { id, name, pw, avatar } }` 字典
- `puli_posts` — 貼文陣列 `{ id, authorId, authorName, authorAvatar, topic, content, image, likes[], comments[], time }`
- `puli_session` — 目前登入使用者物件的快照

`avatar` 與 `image` 欄位儲存 base64 Data URL（`FileReader.readAsDataURL`）。

### CSS 設計系統

所有顏色、間距、字型皆定義於 `:root` 的 CSS custom properties（`--accent`、`--bg`、`--surface`、`--border` 等）。新增樣式時使用這些變數，不要寫 hardcode 色值。

### XSS 防護

所有使用者輸入在渲染前必須通過 `escHtml(s)` 處理；`post.image` / `user.avatar` 是 base64，直接放入 `src` 屬性無需 escape。
