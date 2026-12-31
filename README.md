# 原創工具集 — original-tools

> 收錄個人原創工具，透過 GitHub Pages 以子路徑統一部署。多數工具為純前端；需要即時連線的工具會使用安全的外部後端。

**創作者**：官毅明

**線上總覽**： https://ymguan3-boop.github.io/original-tools/

---

## 工具一覽

| 工具 | 說明 | 線上連結 | 原倉庫 |
|------|------|----------|--------|
| **QR 連結產生器** | 輸入網址即時產生高畫質 QR Code，支援顏色/尺寸/邊距/容錯等級，PNG/SVG 下載 | [開啟](https://ymguan3-boop.github.io/original-tools/qr-platform/) | [qr-platform](https://github.com/ymguan3-boop/qr-platform) |
| **PDF 轉語音影片模組** | 匯入 PDF 自動偵測底線段落，中文語音逐段朗讀 + 黃色高亮字幕，錄製為 WebM 影片 | [開啟](https://ymguan3-boop.github.io/original-tools/pdf-voice-video/) | [pdf-voice-video](https://github.com/ymguan3-boop/pdf-voice-video) |
| **PDF 智慧影音製作系統（僅桌面版）** | Windows EXE 啟動 HTML；自動檢查 Python，提供官方下載；可選裝 ComfyUI／Wan2.2／MuseTalk／SadTalker，不提供新版工具線上版 | [下載 Windows 桌面版 ZIP](https://ymguan3-boop.github.io/original-tools/pdf-ai-video-studio/pdf-ai-video-studio-desktop.zip) | 本倉庫 `pdf-ai-video-studio/` |
| **手機遠端協助工作台** | 4 位數配對、手機鏡頭、雙向語音、文字訊息及即時畫面標記 | [開啟](https://ymguan3-boop.github.io/original-tools/mobile-remote-assist/) | 本倉庫 `mobile-remote-assist/` |
| **映伴 NearCast** | Android 手機螢幕投放，提供手機與 Android TV 安裝檔、網址投放及離線直連說明 | [下載與投放](https://ymguan3-boop.github.io/original-tools/nc/) | [本倉庫 nc/](nc/) |
| **映控 RelayFern（雙端 0.1.5 測試版）** | 手機遙控 Android TV，掃碼配對、滑鼠板、文字與本機語音輸入、經授權的 TV 即時畫面；私人區網使用 | [雙 APK 下載與說明](https://ymguan3-boop.github.io/original-tools/relayfern/) | [本倉庫 relayfern/](relayfern/) |
| **工程照片 AI 交叉稽核系統** | 多資料夾交叉比對工程照片，一次分析即完成 DINOv2 本機特徵評分，判定重複請款風險，產生差異說明並匯出 Word 查核報告 | [開啟](https://ymguan3-boop.github.io/original-tools/image-audit/) | 本倉庫 `image-audit/` |
| **工程照片稽核 — 本機桌面版** | 同上，但打包為可離線執行的桌面版：雙擊 `start.bat` 即啟動本機伺服器並開啟瀏覽器，模型內建不需下載，完全離線 | 解壓縮 `desktop/` 後雙擊 `start.bat` | 本倉庫 `desktop/` |
| **施工品質缺失檢測助手** | 上傳施工照片，AI 辨識缺失並直接在照片上框出範圍，輸出缺失類型、態樣說明、原因分析、承包廠商缺失評估與改善對策；自動挑選免費影像模型，失敗時依序改用下一個 | [開啟](https://ymguan3-boop.github.io/original-tools/construction-qc/) | 本倉庫 `construction-qc/` |

> QR 與舊版 PDF 工具為純前端；新版 PDF 智慧影音製作系統改為**僅提供 Windows 桌面版 ZIP**，其 HTML 只在使用者電腦的本機服務開啟，不部署新版線上介面。遠端協助工具的靜態前端部署於 GitHub Pages，配對與短效 LiveKit 憑證由既有 Sites 後端安全提供；秘密金鑰不在本倉庫。
> 映伴 1.5.1 是目前最新下載版，提供手機、Android TV APK 與音訊選擇、短測試音、接收診斷。1.5 區網影音已實機確認；1.5.1 已通過簽章核對及音訊單元測試，實機與跨網影音待驗收。[下載與使用說明](https://ymguan3-boop.github.io/original-tools/nc/)。
> 映控 0.1.5 加入端到端指令診斷、TV 實際動作回報並修正 Android 9 自有練習頁焦點視窗誤判；TV 保留 Android 9 相容性，獨立簽章、封裝與核心測試通過，實際 TV、YouTube 與映伴並行相容性尚待驗收。僅限可信私人區網；不提供跨網中繼。
> 工程照片 AI 交叉稽核為純前端，相似度判定用的 DINOv2 模型在使用者瀏覽器本機執行（背景執行緒，操作不卡頓），**免 API Key、照片不外傳**；差異說明的文字可選填 OpenRouter 金鑰（存於 localStorage），未填時改用規則模板。
> 施工品質缺失檢測助手為純前端，需自備 **OpenRouter API 金鑰**（存於瀏覽器 `localStorage`，不上傳本倉庫）。照片僅在按下分析時傳送至 OpenRouter 進行視覺辨識，金鑰與照片都不會經過本站伺服器。

## 下載本機桌面版

**PDF 智慧影音製作系統（Windows x64 ZIP，無線上版）：** [點擊下載](https://ymguan3-boop.github.io/original-tools/pdf-ai-video-studio/pdf-ai-video-studio-desktop.zip)。完整解壓縮後雙擊 `啟動PDF智慧影音.exe`。自動檢查 Python 3.10–3.14；若缺少則提示並導向 [Python 官方 Windows 下載](https://www.python.org/downloads/windows/)。進階 ComfyUI 未偵測到運作時會提示並提供 [ComfyUI 官方下載](https://www.comfy.org/download)。模型需額外選裝，請參閱 [新版操作說明](pdf-ai-video-studio/README.md)。

**工程照片 AI 稽核桌面版（原有）：**

- **Release 頁面**：<https://github.com/ymguan3-boop/original-tools/releases/tag/v1.1.0>
- 下載 `desktop-release.zip`（約 25MB），解壓縮後雙擊 `start.bat` 即可。
- 需要 Python 3.8+，模型已內建，完全離線。

## 倉庫結構

```
original-tools/
├── index.html              # 集合首頁（總覽 + 導向）
├── qr-platform/            # 由 D:\opencode_0519\qr-platform 複製（排除 node_modules/dist）
│   └── client/             # 前端原始碼，部署時自動建置
├── pdf-voice-video/        # 由 D:\opencode_0519\pdf-voice-video 複製
│   ├── index.html
│   ├── lib/pdf.min.js
│   └── ...
├── pdf-ai-video-studio/      # 新版獨立 PDF AI 影音工作室（靜態前端＋Windows 桌面版）
│   ├── index.html, app.js, style.css
│   ├── desktop/            # Windows GUI 啟動器，檢查 Python 和啟動 HTML
│   └── local-service/      # Python 本機 LLM／Edge-TTS／ComfyUI 接頭；不公開部署
├── mobile-remote-assist/    # 手機遠端協助 GitHub Pages 前端
│   ├── index.html
│   ├── helper.html
│   ├── mobile.html
│   └── ...
├── nc/                     # 映伴 NearCast 下載、投放入口與使用說明
│   ├── index.html, README.md, NOTICES.txt
│   └── apk/               # 手機與 Android TV 簽署版、SHA256SUMS.txt
├── relayfern/              # 映控 Android TV 遙控器，測試版雙 APK、說明、授權及原始碼 ZIP
├── image-audit/            # 工程照片 AI 交叉稽核（React + Vite，部署時自動建置）
│   ├── src/App.tsx         # 主程式：一次分析、差異說明、Word 匯出
│   ├── src/embedWorker.ts  # 背景執行緒：縮圖 + 像素特徵 + DINOv2 推論
│   ├── src/dinoClient.ts   # Worker 單例用戶端（Promise 化 init/analyze/terminate）
│   ├── src/embedCache.ts   # IndexedDB 嵌入向量快取
│   ├── vite.config.ts      # base: /original-tools/image-audit/
│   └── ...
├── desktop/                # 本機桌面版（離線，雙擊 start.bat 執行）
│   ├── index.html, assets/ # 網頁應用程式（base=/ 建置）
│   ├── models/             # DINOv2-small 模型（約 23MB，ONNX q8）
│   ├── start.bat           # 啟動本機伺服器並開啟瀏覽器
│   ├── stop.bat            # 停止伺服器
│   └── README.md
├── construction-qc/        # 施工品質缺失檢測助手（純前端單檔）
│   └── index.html          # 上傳照片 → OpenRouter 視覺模型 → 框選標註 + Markdown 報告
└── .github/workflows/deploy.yml  # 建置並部署至 Pages
```

## 本地開發

```bash
# 集合首頁（靜態，無需建置）
open index.html

# QR 工具（需建置）
cd qr-platform/client
npm install
npm run dev      # http://localhost:5173/original-tools/qr-platform/
npm run build

# PDF 工具（純靜態）
open pdf-voice-video/index.html

# 工程照片 AI 交叉稽核（需建置）
cd image-audit
npm install
npm run dev      # http://localhost:5174/original-tools/image-audit/
npm run build

# 遠端協助前端（需透過 HTTP 伺服器開啟，不能直接雙擊檔案）
npx serve .
```

> 施工品質缺失檢測助手（`construction-qc/index.html`）是單檔純前端，直接雙擊即可開啟；需在頁面上填入自己的 OpenRouter API 金鑰才能分析。

## 部署

已設定 `.github/workflows/deploy.yml`，推送至 `main` 即自動：
1. 安裝並建置 `qr-platform/client`（`base: /original-tools/qr-platform/`）與 `image-audit`（`base: /original-tools/image-audit/`）
2. 組裝 `deploy/` 目錄：集合首頁、QR 建置輸出、舊版 PDF 工具、**新版 PDF 智慧影音桌面 ZIP（不含線上 HTML）**、遠端協助前端、映伴入口與經 SHA-256 校驗的 APK、映控下載頁與 APK、工程照片稽核建置輸出及施工品質缺失檢測助手
3. 透過 `actions/deploy-pages` 發布至 `https://ymguan3-boop.github.io/original-tools/`

首次使用需至 GitHub： **Settings → Pages → Build and deployment → Source: GitHub Actions**（已由 CLI 自動設定）。

## 維護

- 原倉庫（`qr-platform`、`pdf-voice-video`）仍獨立維護；本倉庫為彙整發行用。遠端協助程式的秘密設定只存在伺服器端，不得提交到 GitHub。
- 新增工具：複製至子目錄，並在 `index.html` 與 `README.md` 加入卡片，最後同步 `deploy.yml`。

## 創作者

官毅明

## 授權

MIT
