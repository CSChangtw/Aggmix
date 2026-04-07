# 砂石最佳級配混合比計算系統 — PWA

**Fuller's Curve · ASTM C136 混凝土骨材級配混合比設計與優化工具**

---

## 🚀 安裝為桌面 / 手機 App（PWA）

### 方法一：GitHub Pages（推薦）

1. 在 GitHub 建立新 Repository（例如 `aggregate-mix-pwa`）
2. 將本資料夾所有檔案上傳至 Repository 根目錄
3. 至 **Settings → Pages → Source** 選擇 `main` branch，目錄選 `/ (root)`
4. 儲存後等待約 1 分鐘，GitHub 會提供網址（如 `https://your-name.github.io/aggregate-mix-pwa/`）
5. 用瀏覽器開啟此網址，點擊網址列旁的「安裝」圖示 ➕ 即可安裝到主畫面

### 方法二：本機直接開啟（需簡易伺服器）

```bash
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

開啟 `http://localhost:8080` 後即可安裝 PWA。

> ⚠️ 直接雙擊 `index.html` 無法啟用 Service Worker（需要 http/https 協定）

---

## 📁 檔案結構

```
/
├── index.html          # 主程式（完整單頁應用）
├── manifest.json       # PWA 清單
├── sw.js               # Service Worker（離線快取）
├── icon.png            # 原始圖標
└── icons/
    ├── icon-72x72.png
    ├── icon-96x96.png
    ├── icon-128x128.png
    ├── icon-144x144.png
    ├── icon-152x152.png
    ├── icon-192x192.png
    ├── icon-384x384.png
    ├── icon-512x512.png
    ├── icon-192x192-maskable.png
    └── icon-512x512-maskable.png
```

---

## ✨ 功能特色

- **篩分析輸入**：ASTM C136 細骨材 / 粗骨材篩號，支援最多 4 種粒料
- **理想級配曲線**：轉化 Fuller 曲線，n 值可調（0.2 ~ 0.6），支援 5 種混凝土類型
- **最佳混合比計算**：數值搜尋法（步長 1% / 2.5% / 5%），窮舉最小 S 值
- **報告列印**：一鍵生成 PDF 品質報告，含級配曲線圖與偏差評估
- **PWA 離線使用**：安裝後無網路也可正常計算

---

## 🛠 技術規格

| 項目 | 說明 |
|------|------|
| 框架 | 純 HTML / CSS / JavaScript（無需建置工具） |
| 圖表 | Chart.js 4.4.1 |
| 字型 | Noto Sans TC、JetBrains Mono |
| PWA | Service Worker + Web App Manifest |
| 相容性 | Chrome 80+、Edge 80+、Safari 14+、Firefox 79+ |

---

© 2026 砂石最佳級配混合比計算系統
