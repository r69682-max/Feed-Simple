飼料配方試算系統 — iPhone 安裝說明（PWA，不需 Apple 開發者帳號）

1. 把本資料夾全部檔案上傳到任何 HTTPS 網站空間
   （例如 GitHub Pages、Netlify、Cloudflare Pages，皆可免費；請勿只放在本機或 http）。
2. 用 iPhone 的 Safari 開啟該網址。
3. 點下方「分享」按鈕 → 「加入主畫面」→ 完成。
   主畫面會出現「飼料配方」圖示，開啟後是全螢幕 App，離線也可使用。

注意：
- 資料存在 iPhone 該 App 內（與 Safari 分開），刪除 App 或清除網站資料會遺失，請定期用「儲存為 CSV」備份。
- 「儲存為 CSV」在 iPhone 會下載到「檔案」App 的下載項目；iOS 不支援網頁自選資料夾。

若要上架 App Store 或製作 .ipa：需要 Mac + Xcode + Apple Developer 帳號（年費 99 美元）。
可用 Capacitor 包裝本資料夾：
  npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/ios
  npx cap init 飼料配方 com.example.feed --web-dir=.
  npx cap add ios && npx cap open ios
再於 Xcode 設定簽署後執行或封存。
