# 映伴 NearCast 1.3.0

把 Android 手機的螢幕投到 Android TV 或電腦。兩端要接上允許裝置互通的私人區網，手機使用者每次都需要確認分享。

**[下載與操作指南](https://ymguan3-boop.github.io/original-tools/nc/)　·　[開啟網址投放](https://nc-tv.kyo1216kimo.chatgpt.site/)**

## 安裝檔

| 裝置 | 下載 | 大小 | 套件 |
| --- | --- | --- | --- |
| Android 手機 | [手機版 APK](https://ymguan3-boop.github.io/original-tools/nc/apk/NearCast-1.3-Phone.apk) | 23,262,410 位元組 | `tw.nearcast` |
| Android TV | [TV 接收版 APK](https://ymguan3-boop.github.io/original-tools/nc/apk/NearCast-1.3-TV.apk) | 82,624 位元組 | `tw.nearcast.tv` |

兩者皆需 Android 8.0 以上。請先核對 [SHA-256](apk/SHA256SUMS.txt)。手機版可直接更新同簽章的 1.2，TV 版是獨立接收程式。若 Android 阻擋安裝，請先確認檔案及裝置政策，只對真正開啟 APK 的來源手動開啟安裝權限，完成後可關閉。安裝前的提示由系統安裝器顯示。手機首次開啟會顯示安裝或更新完成。

## 選擇投放方式

1. **電腦或電視瀏覽器**　請在網址列開啟 [映伴入口](https://ymguan3-boop.github.io/original-tools/nc/)，選「網址投放」。瀏覽器會前往 `https://nc-tv.kyo1216kimo.chatgpt.site/`，在該頁產生一次性 QR Code。手機點「掃描配對」，或用「手動配對」輸入 20 碼，IP 留空。核對網域，選「區網直連」，輸入接收頁的六位數並確認 Android 分享範圍。看到憑證警告就停止。
2. **映伴 TV**　用電視瀏覽器或經允許的隨身碟、檔案傳輸方式，將 TV 版 APK 放到電視後安裝。開啟「映伴 TV」，在手機掃電視上的 QR Code，或輸入 TV 的 IP 與 20 碼。用遙控器允許正確的手機連線，在手機同意分享。原生直連不需網際網路。
3. **完全離線網址**　手機選「完全離線 · 瀏覽器直連網址」。在筆電或電視的網址列完整輸入手機顯示的 http:// 網址、連接埠與最後六位數。不要輸入 Google 搜尋框。按「開始配對」，在手機輸入接收畫面的六位數後授權。HTTP 入口沒有網站憑證，影音另以 AES-GCM 保護，只適合可信任的私人區網。
4. **投放期間**　瀏覽器可自動跟隨旋轉，或選直式、橫式與全螢幕。Esc 只退出全螢幕。長時間使用請接電，手機可勾選投放期間保持螢幕開啟。原生 TV 與支援的 HTTPS 瀏覽器會請求保持亮屏，仍受系統休眠和管理政策限制。手機按「停止投放」、接收頁按「停止接收」，或在 TV 按返回鍵。重新擷取須再次同意。

## 部署和使用範圍

GitHub Pages 只提供靜態說明及公開 APK。接收頁與配對 API 同源，配對時使用網際網路交換加密連線資料，影音採區網 WebRTC 直連。配對碼兩分鐘到期，不影響已授權的投放。沒有跨網影音中繼，也不需要筆電另裝程式或開入站服務。

兩台 Android 12 模擬器已測安裝及原生直連，離線網址另經 Chromium 收畫。正式版手機至固定 HTTPS 接收頁的 WebRTC 完整投放、實體手機與電視、Edge、公司網路、硬體熱點及兩小時連續播放仍待驗證。DRM 與系統保護的內容可能黑畫面或無聲。

[授權與第三方聲明](NOTICES.txt)
