# 毛孩使用說明書 PetHandover TW

寄養交接卡＋情境處理指引，出國加班交給保姆不怕漏。

## 📱 手機測試
https://t1ina2003.github.io/261212_PetHandover_TW/

## 趨勢與稀缺證據
2025 年台灣犬貓約 320.5 萬隻，多於 0–14 歲孩童 268.2 萬（https://www.taiwannews.com.tw/news/6387208 ）；寵物照護市場持續成長（https://www.marketresearch.com/Euromonitor-International-v746/Pet-Care-Taiwan-45432881/ ）。稀缺：寄養交接資訊散落在 LINE 對話，缺結構化交接卡與情境指引。

## 功能
純前端 MVP（HTML/CSS/JS 單檔），手機優先，資料存 localStorage，不需註冊、無後端、無 API key。打開上方連結即可互動測試，含範例資料。

## 三個 AI 分工
Codex CLI 主導設計（提出毛孩使用說明書情境指引）；Claude 建議照護打卡時間軸（本版以每日任務勾選實現）；Antigravity 建議免登入分享（本版以複製交接卡文字實現）。
協調者（Muse）先做 Threads/Facebook/Dcard 與新聞趨勢研究，整理同一份 brief，以非互動模式呼叫 Claude Code（`claude -p`）、Codex CLI（`codex exec`）、Antigravity（`agy -p`），要求回傳：三方向核心功能、最推薦方向、差異化點子；再收斂實作。

## Gitflow
- `main`：穩定版，GitHub Pages 從此發布
- `develop`：整合分支
- `feature/mvp`：主要功能開發，完成後 merge 回 `develop`，再 merge 到 `main`

## 後續可發展
帳號與多人同步、即時資料串接、分享連結、推播提醒、變現模式驗證（訂閱／媒合／抽成）。
