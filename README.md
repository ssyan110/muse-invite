# Muse 邀請碼交流 · Trao đổi mã mời Muse

雙語（繁體中文＋越南語同時顯示）的 Muse 邀請碼交流單頁網站，參考原站 `muse-invite.mychat-aa.workers.dev` 的機制重做、UI 升級。

Trang trao đổi mã mời Muse song ngữ (tiếng Trung phồn thể + tiếng Việt hiển thị cùng lúc).

## 功能 / Tính năng

- 🎁 **索取邀請碼 / Nhận mã mời** — 隨機抽一組，剩餘次數扣 1 次，完整邀請碼只顯示給索取的人
- 💌 **分享我的邀請碼 / Chia sẻ mã mời** — 邀請碼 6 碼（A–Z、0–9）＋剩餘次數 1–30，分享後 48 小時自動下架
- ⭐ **目前分享中的邀請碼 / Mã đang được chia sẻ** — 只顯示前 4 碼（`XXXX••••`），隨機最多 5 組，可重新整理、顯示全部、回報失效
- 📊 即時統計：可用邀請碼 / 剩餘使用次數 / 累計被索取
- 📖 如何兌換：先記下邀請碼 → `muse.ai/join` 註冊 → 加入後 48 小時內在「設定 → 兌換邀請碼」輸入，雙方各得 10 億 Muse 代幣

## 發佈 / Triển khai

GitHub Pages 靜態網站，無後端、無需登入：

- 網址：`https://ssyan110.github.io/muse-invite/`
- 啟用方式：GitHub repo → Settings → Pages → Branch 選 `main`、資料夾 `/ (root)` → Save

## 重要說明：靜態版的限制 / Lưu ý quan trọng

本站是靜態網站，沒有中央伺服器／資料庫：

- 訪客在自己瀏覽器分享的邀請碼，存在該訪客裝置的 `localStorage`，不會自動同步給所有人。
- 想讓別人拿到同一組邀請碼，請用分享連結：`https://ssyan110.github.io/muse-invite/?share=ABC123&left=25`，對方打開連結就會自動加入該組。
- 頁面內建的起始邀請碼，是 2026-12-10 公開在社群／GitHub 上分享的邀請碼，僅供交流參考，不保證仍有效；失效請用「回報失效」移除、再索取下一組。
- 若要全站共用的即時邀請碼池，需要一個後端（例如 Cloudflare Workers + KV，像原站那樣），靜態 GitHub Pages 做不到。

## 檔案 / Tệp

- `index.html` — 全部內容（HTML + CSS + JS）在單一檔案，方便直接部署
