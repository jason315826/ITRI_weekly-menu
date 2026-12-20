# ITRI_weekly-menu 完整上傳包

## 目錄結構
- `index.html`：正式區前台
- `admin.html`：正式區後台（含離線／上線模式切換與提示）
- `menu.json`：正式區菜單資料
- `manifest.json`：正式區 PWA 設定
- `sw.js`：正式區 Service Worker
- `test/index.html`：測試區前台（讀取 `test_chiabenOfflineDraft`，無草稿時讀取 `../menu.json`，含一鍵清除草稿回底稿）
- `test/admin.html`：測試區後台（鎖定不對 GitHub 執行 PUT 發布，僅寫入本機草稿，含一鍵還原底稿）
- `test/manifest.json`：測試區 PWA 設定
- `test/sw.js`：測試區 Service Worker（獨立快取 `chiaben-test-v15-test`）

## 注意事項
1. 本壓縮包不包含原本 repo 的 `icons/` 圖示資料夾；上傳至 `jason315826/ITRI_weekly-menu` 時請保留原有的 `icons/` 目錄。
2. 正式區與測試區共用 `menu.json` 底稿，測試區操作不會變更正式區資料。
